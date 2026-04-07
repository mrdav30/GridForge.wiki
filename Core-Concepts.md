# Core Concepts

This page defines the vocabulary of GridForge. If `Getting Started` answers "how do I make the first thing work?", this page answers "what are the important pieces, and how do they relate to each other?"

The goal here is shared understanding, not full API reference coverage. If you understand the concepts below, the rest of the wiki and codebase becomes much easier to navigate.

## The Concept Stack

GridForge is easiest to reason about as a stack of layers:

1. `GlobalGridManager` owns global setup, reset, registration, and lookup.
2. `GridConfiguration` defines snapped world-space bounds for a grid.
3. `VoxelGrid` owns one grid's voxels, scan cells, neighbors, and versioned state.
4. `Voxel` is the per-cell unit of occupancy, obstacles, partitions, and adjacency.
5. `ScanCell` is the query-oriented overlay used to accelerate occupant scans.
6. Managers and utilities such as `GridScanManager`, `GridObstacleManager`, `GridOccupantManager`, and `GridTracer` mutate or query those structures.

Most runtime work boils down to:

- convert world space into snapped grid space
- resolve a grid and voxel
- query or mutate state
- react to version, occupancy, or obstacle changes

## Global State Is A Feature, Not An Accident

One of the most important concepts in GridForge is that the world is coordinated through a shared global manager.

`GlobalGridManager` is responsible for:

- initializing the library with `Setup()`
- clearing shared state with `Reset()`
- registering and removing grids
- spatial hashing for fast grid lookup
- resolving world positions or global voxel indices back to active grids and voxels

This means GridForge is not primarily an instance-local grid library. If you forget that, you will usually run into one of these problems:

- lookups fail because `Setup()` was never called
- tests leak state into one another
- duplicate or stale grids stay registered longer than expected

## World Space, Grid Space, And Snapping

GridForge constantly moves between three different coordinate views:

| Coordinate View | What It Represents | Common Type |
| --- | --- | --- |
| World space | Absolute positions in your simulation or game world | `Vector3d` |
| Grid-local space | Integer voxel coordinates inside one grid | `VoxelIndex` |
| Global voxel identity | A voxel coordinate plus the grid it belongs to | `GlobalVoxelIndex` |

Snapping is a core behavior, not a corner case:

- `GridConfiguration` snaps incoming bounds to the active voxel size.
- Voxel lookup converts a world position into a zero-based `VoxelIndex`.
- Tracing and blocker coverage are evaluated against snapped bounds.

When results seem off by one cell, the first question to ask is usually: "what did this position snap to?"

## `GridConfiguration`

`GridConfiguration` is the input contract for creating a grid.

It defines:

- `BoundsMin`
- `BoundsMax`
- `ScanCellSize`

Important details:

- Bounds are normalized and snapped during construction.
- `ScanCellSize` is expressed in voxels, not world units.
- `GridCenter` is derived from the snapped bounds.
- `ToBoundsKey()` creates the exact identity key used to prevent duplicate grid registration.

Conceptually, `GridConfiguration` is where raw world-space intent turns into deterministic grid-ready input.

## `VoxelGrid`

`VoxelGrid` is the main container for a single registered grid. It owns both the primary voxel data and the secondary scan-cell overlay.

Key responsibilities:

- calculating width, height, length, and total size from snapped bounds and voxel size
- generating voxels
- generating scan cells
- tracking neighboring grids
- tracking obstacle and occupancy state at the grid level
- exposing lookup helpers such as `TryGetVoxel(...)`, `TryGetVoxelIndex(...)`, and `TryGetScanCell(...)`

Useful mental model:

- `GlobalGridManager` answers "which grid?"
- `VoxelGrid` answers "which cell inside that grid?"

## `Voxel`

`Voxel` is the core cell unit in GridForge. If you attach gameplay or simulation meaning anywhere in the system, it usually lands here.

A voxel tracks:

- its local coordinate through `VoxelIndex`
- its global coordinate through `GlobalVoxelIndex`
- its world-space position
- its scan-cell membership via `ScanCellKey`
- obstacle count and obstacle tokens
- occupant count
- attached partitions
- cached neighbor relationships
- whether it is a boundary voxel

Common voxel state flags:

- `IsBlocked`: at least one obstacle is applied
- `IsOccupied`: at least one occupant is present
- `HasVacancy`: the voxel can accept more occupants
- `IsBoundaryVoxel`: the cell touches a grid boundary and may care about cross-grid neighbor updates

The voxel is where several independent systems meet: pathing logic, occupancy, blockers, metadata, and adjacency.

## `ScanCell`

`ScanCell` is a query acceleration layer built on top of voxels. It is not a replacement for voxels; it is an overlay that groups many voxels together for faster occupant scanning.

A scan cell:

- belongs to exactly one grid
- is identified by a grid-local `CellKey`
- tracks occupants bucketed by `GlobalVoxelIndex`
- knows whether it currently contains any occupants

Why scan cells exist:

- Occupant scans should not inspect every voxel in a grid.
- Grouping voxels into larger query buckets makes radius and area scans much cheaper.
- Active scan cells let the system focus work on regions that actually contain occupants.

If voxels are the source of truth for cell state, scan cells are the fast path for occupant-oriented queries.

## Obstacles, Blockers, And Occupants

These concepts are related, but they are not interchangeable.

### Obstacles

Obstacle state lives on voxels and is managed through `GridObstacleManager`.

An obstacle:

- increments a voxel's obstacle count
- marks that voxel as blocked
- contributes to the owning grid's obstacle count
- is tracked by a `BoundsKey` token so duplicate additions can be prevented

Obstacle state is low-level and voxel-centric.

### Blockers

Blockers are higher-level world-space objects that apply obstacle state to many voxels at once.

Important blocker concepts:

- `Blocker` is the abstract base behavior
- `BoundsBlocker` is the concrete bounds-driven implementation in this repo
- blockers use traced coverage to find the voxels they affect
- blockers can stack, which means one voxel can be blocked by more than one blocker token
- blocker removal should only remove the obstacle state associated with that blocker

Conceptually:

- blockers operate in world-space regions
- obstacles are the voxel-level result of blocker application

### Occupants

Occupants are dynamic entities that live in voxels and are indexed through scan cells.

`IVoxelOccupant` requires:

- a stable `GlobalId`
- a world-space `Position`
- an `OccupantGroupId`
- an `OccupyingIndexMap` that tracks which voxel indices and scan-cell tickets the occupant currently owns

`GridOccupantManager` handles registration and removal, while `GridScanManager` handles retrieval and filtering.

Conceptually:

- obstacles answer "can something move or exist here?"
- occupants answer "what is currently here?"

## Partitions

Partitions are attachable pieces of typed metadata or behavior that live on a voxel.

`IVoxelPartition` defines the lifecycle:

- `SetParentIndex(...)`
- `OnAddToVoxel(...)`
- `OnRemoveFromVoxel(...)`

The voxel stores partitions through `PartitionProvider<IVoxelPartition>`, keyed by exact concrete type. That means a voxel can efficiently answer questions like:

- does this voxel have a partition of type `T`?
- can I retrieve the typed partition `T`?
- can I remove that partition cleanly?

Partitions are the main extension hook for adding custom domain-specific meaning to a voxel without baking that meaning into the core library.

## Identity Types

Two small types carry a lot of the system's meaning:

### `VoxelIndex`

`VoxelIndex` is the local coordinate of a voxel inside one grid.

Use it when:

- you are already inside a known grid
- you want integer cell coordinates
- you are moving around locally inside one voxel array

### `GlobalVoxelIndex`

`GlobalVoxelIndex` ties a voxel coordinate to the grid that owns it.

Use it when:

- a reference must survive beyond the immediate local grid context
- you are moving data across systems
- a scan cell, blocker, or occupant needs to refer back to a specific voxel unambiguously

As a rule:

- local work uses `VoxelIndex`
- cross-system or persisted references use `GlobalVoxelIndex`

## Neighbor Awareness

GridForge models 26 possible neighbor directions around a voxel through `SpatialDirection` and `SpatialAwareness`.

Those directions include:

- 6 axis-aligned neighbors
- 12 two-axis diagonals
- 8 three-axis diagonals

This matters in two places:

- voxel-to-voxel adjacency inside a grid
- grid-to-grid relationships across shared boundaries

Boundary voxels are especially important because they may need to invalidate or rebuild cached neighbor relationships when neighboring grids are added or removed.

## Coverage And Query Flow

Many of GridForge's higher-level features use the same basic pattern:

1. Start with world-space input.
2. Snap or normalize it to voxel-aligned bounds.
3. Resolve the affected grids.
4. Resolve the affected voxels or scan cells.
5. Apply or retrieve state.

`GridTracer` is the shared utility that helps translate lines and bounding regions into covered voxel or scan-cell sets. That is why blocker behavior, multi-grid coverage, and scan workflows all feel structurally similar once you look under the hood.

## Pooling And Lifetime

GridForge is allocation-conscious. Several internal structures are pooled, including grids, voxels, scan cells, and temporary collections.

The concept to keep in mind is ownership:

- some data is safe to inspect immediately and forget
- some data is reused after reset or release
- pooled collections should not be treated as long-lived unless the API clearly gives ownership to the caller

This is one of the reasons `Reset()` and cleanup behavior matter so much in both runtime systems and tests.

## The Fastest Reliable Mental Model

If you only keep one picture in your head, keep this one:

- a `GridConfiguration` defines snapped bounds
- `GlobalGridManager` registers the grid and finds it later
- `VoxelGrid` owns the cells and scan overlay inside those bounds
- `Voxel` is the real unit of occupancy, obstacles, partitions, and neighbors
- `ScanCell` makes occupant queries faster
- blockers and tracers convert world-space regions into voxel mutations
- occupants and partitions add meaning on top of the base cell model

## Where To Go Next

- [Getting Started](Getting-Started) for the first-run workflow
- [Common Workflows](Common-Workflows) for task-oriented usage patterns
- [Architecture Overview](Architecture-Overview) for subsystem boundaries and responsibilities
- [GlobalGridManager](GlobalGridManager) when you want to dive into lifecycle, registration, and lookup behavior

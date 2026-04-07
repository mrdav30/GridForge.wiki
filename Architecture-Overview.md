# Architecture Overview

This page is the high-level map of how GridForge is put together. It sits between the concept pages and the subsystem deep dives: broad enough to explain the whole system, but concrete enough to show where responsibilities live and how requests move through the code.

If you only need one sentence, it is this:

GridForge is a global, deterministic voxel-grid system where `GlobalGridManager` coordinates registered grids, `VoxelGrid` owns per-grid state, `Voxel` is the core mutable cell model, `ScanCell` accelerates occupant queries, and managers plus tracers provide the mutation and query workflows built on top of that state.

## Architectural Shape

GridForge is organized as a small set of cooperating layers:

| Layer | Main Types | Primary Responsibility |
| --- | --- | --- |
| Global coordination | `GlobalGridManager` | Setup, reset, registration, spatial hashing, top-level lookup, global events |
| Configuration and identity | `GridConfiguration`, `BoundsKey`, `VoxelIndex`, `GlobalVoxelIndex` | Stable input, snapped bounds, and cross-system identity |
| Per-grid storage | `VoxelGrid`, `Voxel`, `ScanCell` | Core spatial data, local lookup, grid neighbors, occupancy and obstacle state |
| Mutation services | `GridObstacleManager`, `GridOccupantManager`, `Blocker` | Safe state changes, events, and higher-level world-space mutations |
| Query services | `GridScanManager`, `GridTracer` | Radius scans, filtered retrieval, line tracing, coverage enumeration |
| Extension and diagnostics | `IVoxelOccupant`, `IVoxelPartition`, `PartitionProvider`, `GridForgeLogger` | Domain integration, metadata hooks, logging and debugging |

## Repository Layout By Responsibility

The folder layout follows those architectural boundaries fairly closely:

| Path | Architectural Role |
| --- | --- |
| `src/GridForge/Configuration` | Grid creation inputs and bounds identity |
| `src/GridForge/Grids/Managers` | Global orchestration and mutation/query manager APIs |
| `src/GridForge/Grids/Nodes` | Concrete runtime storage types: `Voxel` and `ScanCell` |
| `src/GridForge/Grids/Support` | Pooled resources and event payload types |
| `src/GridForge/Spatial` | Shared coordinate, direction, occupant, and partition abstractions |
| `src/GridForge/Blockers` | World-space obstacle application on top of tracer coverage |
| `src/GridForge/Support` | Cross-cutting query result groupings like `GridVoxelSet` |
| `src/GridForge/Utility` | Tracing and logging infrastructure |

## The Main Runtime Loop

Most operations in the library follow the same broad path:

```text
world-space input
  -> optional snap / normalize
  -> global grid lookup
  -> per-grid voxel or scan-cell lookup
  -> query or mutation
  -> version / event / cache updates
```

That pattern stays recognizable whether you are:

- resolving a position into a voxel
- scanning for nearby occupants
- applying a blocker across multiple grids
- moving between neighbor voxels

## Core Data Ownership

GridForge is easiest to understand when you separate who owns what.

### `GlobalGridManager` owns

- global active/inactive lifecycle
- the current voxel size and spatial hash cell size
- the active grid bucket
- exact-bounds duplicate tracking
- the spatial hash used for coarse grid lookup
- global versioning and grid-level events

### `VoxelGrid` owns

- one grid's snapped bounds and dimensions
- its 3D voxel array
- its scan-cell overlay
- the set of active scan cells
- neighboring grid relationships
- per-grid obstacle and occupancy summary state
- per-grid versioning

### `Voxel` owns

- local and global identity
- cell-level occupancy state
- cell-level obstacle state
- attached partitions
- boundary awareness
- cached voxel-neighbor relationships

### `ScanCell` owns

- a grid-local cell key
- occupant buckets grouped by voxel
- the tickets used to retrieve specific occupants
- fast "is there anything here?" state for scan-oriented queries

## Why The Global Manager Sits At The Top

GridForge is not architected as "many isolated grid instances that never meet." Its design assumes a world where multiple grids may be registered, overlap, load, unload, and participate in common spatial queries.

That is why `GlobalGridManager` sits above everything else:

- it maps snapped bounds to a reusable grid index
- it builds the coarse spatial hash used to find candidate grids quickly
- it links neighboring grids when overlap is valid
- it resolves world-space and global-identity lookups back to active runtime objects

This makes the manager both a coordinator and a boundary object. Many APIs delegate through it first even when the real work is done deeper in the grid model.

## Registration And Construction Flow

Grid registration is one of the clearest examples of the overall architecture:

```text
GridConfiguration
  -> snapped bounds and bounds key
  -> GlobalGridManager duplicate check
  -> pooled VoxelGrid rent
  -> VoxelGrid.Initialize(...)
      -> dimension calculation
      -> scan-cell generation
      -> voxel generation
  -> spatial hash registration
  -> neighbor linking
  -> global add notification
```

This is why grid setup feels "front loaded": much of the deterministic structure is built when the grid is registered, not lazily later.

## Query Architecture

GridForge uses two different query scales:

### Coarse query scale

Handled globally through the spatial hash in `GlobalGridManager`.

Use cases:

- find candidate grids for a world position
- find candidate grids intersecting a traced region
- avoid scanning every registered grid

### Fine query scale

Handled locally through voxels and scan cells inside a `VoxelGrid`.

Use cases:

- resolve a local voxel index
- get a specific voxel or scan cell
- enumerate occupants attached to the relevant scan buckets

Architecturally, this split is one of the library's most important performance decisions.

## Mutation Architecture

Mutation flows are intentionally separated from raw storage so the system can centralize validation, thread coordination, and notifications.

| Mutation Type | Main Entry Point | State Touched |
| --- | --- | --- |
| Obstacles | `GridObstacleManager` | Voxel obstacle tokens/counts, grid obstacle count, grid version, events |
| Occupants | `GridOccupantManager` | Voxel occupant counts, scan-cell buckets, active scan cells, events |
| Region blockers | `Blocker` / `BoundsBlocker` | Traced coverage across one or more grids, obstacle application/removal |
| Partitions | `Voxel.TryAddPartition(...)` | Typed metadata/behavior attached directly to a voxel |

The storage types still expose some direct helpers, but the manager types define the intended runtime workflows.

## Event And Version Model

GridForge uses both events and version numbers to express change.

### Events are used for

- grid add/remove/reset notifications
- grid change notifications after meaningful mutations
- voxel obstacle and occupant notifications
- blocker apply/remove notifications

### Version values are used for

- tracking grid-level mutation history
- helping dependent systems know when cached interpretations may be stale
- tagging voxel state with the grid version it was created or last synchronized against

The architecture uses events for active reactions and versions for passive coherence checks.

## Neighbor Architecture

Neighbor handling is split into two related but distinct problems:

### Grid neighbors

`VoxelGrid` tracks neighboring grids by `SpatialDirection`, but each direction can contain more than one grid.

This is a one-to-many directional map:

- one direction
- potentially multiple neighboring grids

### Voxel neighbors

`Voxel` exposes neighbor lookup in the 26 directions of `SpatialAwareness`.

This is a one-to-one directional lookup:

- one direction
- at most one resolved neighboring voxel

Boundary voxels bridge the two. When grids load or unload, `VoxelGrid.NotifyBoundaryChange(...)` invalidates neighbor caches only on the affected boundary slices instead of on every voxel.

## Scan Architecture

Occupant queries are intentionally not voxel-by-voxel across the whole grid.

Instead:

1. occupants are attached to voxels
2. those occupants are indexed inside a containing `ScanCell`
3. only active scan cells are revisited during many query flows
4. scan results are filtered by actual distance or predicate afterward

That design is why scan cells are a separate overlay instead of just another property on `Voxel`.

## Coverage Architecture

`GridTracer` is the architectural bridge between world-space geometry and cell-level data.

It turns:

- lines into voxel coverage
- bounds into voxel coverage
- bounds into scan-cell coverage

That same utility underpins:

- custom coverage queries
- blocker application
- scan-region enumeration

This is a deliberate reuse point in the architecture. It keeps "what cells does this world-space region touch?" logic in one place instead of duplicating it across mutation systems.

## Pooling As An Architectural Constraint

Pooling in GridForge is not an implementation detail you can ignore. It shapes how objects are created, reset, and reused across the library.

The pooled types include:

- `VoxelGrid`
- `Voxel`
- `ScanCell`
- scan-cell maps
- occupant buckets and dictionaries
- temporary query collections

This has architectural consequences:

- reset behavior must fully clear state
- event-driven code must tolerate reused runtime objects
- query outputs should often be consumed immediately
- stale references can become dangerous if callers assume permanent ownership

## Threading Model

Thread coordination exists, but it is selective rather than universal.

- `GlobalGridManager` uses a reader/writer lock around grid registration and removal.
- `GridObstacleManager` and `GridOccupantManager` use per-grid lock objects for mutation safety.
- Logging is synchronized through `GridForgeLogger`.

This means the architecture acknowledges shared mutable state, but it does not treat every type as independently thread-safe in every context. The safety boundaries are primarily around manager-mediated mutations.

## Extension Boundaries

GridForge exposes extension points in a few deliberate places:

| Extension Point | Purpose |
| --- | --- |
| `IVoxelOccupant` | Integrate your own dynamic entity model with scan-cell indexing |
| `IVoxelPartition` | Attach typed voxel metadata or behavior without changing core types |
| `PartitionProvider<T>` | Store and retrieve typed partition instances by exact concrete type |
| `GridForgeLogger` | Redirect diagnostics without rewriting library internals |

These are the intended seams for project-specific behavior. The architecture generally avoids hardcoding domain logic into the core storage model.

## Architectural Reading Order

If you want to trace the codebase in architectural order, read it like this:

1. `src/GridForge/Grids/Managers/GlobalGridManager.cs`
2. `src/GridForge/Configuration/GridConfiguration.cs`
3. `src/GridForge/Grids/VoxelGrid.cs`
4. `src/GridForge/Grids/Nodes/Voxel.cs`
5. `src/GridForge/Grids/Nodes/ScanCell.cs`
6. `src/GridForge/Grids/Managers/GridOccupantManager.cs`
7. `src/GridForge/Grids/Managers/GridObstacleManager.cs`
8. `src/GridForge/Grids/Managers/GridScanManager.cs`
9. `src/GridForge/Utility/GridTracer.cs`
10. `src/GridForge/Blockers/Blocker.cs`

## Where To Go Next

- [GlobalGridManager](GlobalGridManager) for lifecycle, registration, and spatial hashing
- [VoxelGrid and Voxel Model](VoxelGrid-and-Voxel-Model) for per-grid and per-cell ownership
- [Scan Cells and Query Flow](Scan-Cells-and-Query-Flow) for occupant indexing and scan behavior
- [GridTracer and Coverage](GridTracer-and-Coverage) for world-space tracing and grouped coverage results

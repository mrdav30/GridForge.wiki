# VoxelGrid and Voxel Model

This page explains the two core storage types at the center of GridForge:

- `VoxelGrid`, which owns one grid's runtime state
- `Voxel`, which represents one mutable cell inside that grid

If `GlobalGridManager` is the world coordinator, these are the types that actually hold the world data.

## `VoxelGrid` In One Sentence

`VoxelGrid` is the runtime container for one snapped, registered region of world space.

It owns:

- the grid's bounds and dimensions
- the 3D voxel array
- the scan-cell overlay
- neighboring grid links
- per-grid occupancy and obstacle summary state
- per-grid versioning

## Construction Flow

When a grid is initialized, `VoxelGrid.Initialize(...)` does three important things:

1. stores identity and configuration
2. computes dimensions from snapped bounds and global voxel size
3. generates scan cells and voxels

The dimension math is inclusive on the max bound, which is why a grid from `0` to `2` with voxel size `1` produces three cells on that axis.

## The Main `VoxelGrid` Responsibilities

| Responsibility | Examples |
| --- | --- |
| Local coordinate conversion | `TryGetVoxelIndex(...)`, `FloorToGrid(...)`, `CeilToGrid(...)` |
| Voxel lookup | `TryGetVoxel(...)`, `IsVoxelAllocated(...)` |
| Scan-cell lookup | `GetScanCellKey(...)`, `TryGetScanCell(...)`, `GetActiveScanCells()` |
| Neighbor management | `TryAddGridNeighbor(...)`, `TryRemoveGridNeighbor(...)`, `GetAllGridNeighbors()` |
| Grid summary state | `IsOccupied`, `ObstacleCount`, `Version`, `NeighborCount` |

Architecturally, the grid is the bridge between world-level coordination and cell-level state.

## How Voxels Are Generated

Each voxel is created from:

- a `VoxelIndex`
- a world-space position derived from `BoundsMin + index * VoxelSize`
- a `ScanCellKey`
- a boundary flag
- the grid version at creation time

That initialization gives every voxel both local identity and enough context to participate in later neighbor, blocker, occupant, and partition workflows.

## What A `Voxel` Owns

`Voxel` is the actual cell model. It is where most domain meaning ends up.

A voxel carries:

- `GlobalIndex` and `Index`
- `WorldPosition`
- `ScanCellKey`
- `ObstacleTracker` and `ObstacleCount`
- `OccupantCount`
- partition storage through `PartitionProvider<IVoxelPartition>`
- boundary awareness
- cached neighbors
- `CachedGridVersion`

This is why so many subsystems eventually converge on the voxel model.

## Cell State Categories

It helps to think of voxel state in four buckets:

### Identity state

- where the voxel is
- which grid it belongs to
- what its world position is

### Blocking state

- how many obstacle tokens are applied
- whether the voxel is currently blocked

### Occupancy state

- how many occupants are present
- whether the voxel still has vacancy

### Extension state

- which typed partitions are attached
- what neighbors have been cached

Those categories change for different reasons and on different lifecycles.

## Local Query Model

Once you already have the grid, `VoxelGrid` is the preferred entry point for most local operations.

Typical sequence:

```text
world position
  -> TryGetVoxelIndex(...)
  -> TryGetVoxel(...)
  -> use voxel state or related scan cell
```

This avoids going back through the global manager unnecessarily when you already know which grid you are in.

## Neighbor Model

Neighbor handling spans both `VoxelGrid` and `Voxel`.

### Grid-level neighbors

`VoxelGrid.Neighbors` stores neighboring grid ids by `SpatialDirection`.

Important detail:

- each direction can contain multiple neighboring grids

### Voxel-level neighbors

`Voxel` exposes directional neighbor lookup through `TryGetNeighborFromDirection(...)` and `GetNeighbors(...)`.

Important detail:

- each direction resolves to at most one neighboring voxel

If a local voxel lookup fails at the edge of a grid, the voxel will try to resolve the matching world-space neighbor through the global manager. That is how cross-grid neighbor traversal works.

## Boundary Invalidation

Boundary voxels are special because their cached neighbors may change when adjacent grids load or unload.

`VoxelGrid.NotifyBoundaryChange(...)` invalidates only the affected boundary slices instead of all voxels in the grid.

Architecturally, this is an important performance decision:

- the cache is local
- invalidation is directional
- only boundary cells pay the cross-grid update cost

## Scan-Cell Relationship

Every voxel belongs to exactly one scan cell in its grid.

The grid computes this relationship through:

- local voxel index
- `ScanCellSize`
- derived scan-cell dimensions

This means scan cells are not independent geometry. They are a deterministic overlay derived from the voxel lattice.

## Partitions Live On Voxels, Not Grids

Typed metadata and behavior attach at voxel granularity through:

- `TryAddPartition(...)`
- `TryGetPartition<T>(...)`
- `HasPartition<T>()`
- `TryRemovePartition<T>()`

The grid does not own partition storage directly. It owns the voxels that own the partitions.

That is an important design boundary because it keeps extension data as close as possible to the cell it affects.

## Occupancy And Obstacle Summary State

Some state is intentionally duplicated upward from the voxel to the grid:

- voxel obstacle mutations update `VoxelGrid.ObstacleCount`
- occupant registration maintains `VoxelGrid.ActiveScanCells`
- grid-level flags such as `IsOccupied` summarize whether useful scan data exists at all

This lets higher-level systems ask cheap questions at the grid level before drilling down into individual cells.

## Reset And Reuse

Both grids and voxels are pooled, so reset behavior is part of the architecture.

### Grid reset clears

- voxels
- scan cells
- active scan cells
- neighbor sets
- summary counts
- configuration and identity fields

### Voxel reset clears

- obstacle state
- occupant counts
- partitions
- cached neighbors
- event subscribers
- allocation flags

The architecture depends on reset being thorough because reused pooled objects come back through the same types later.

## Design Consequences

The split between `VoxelGrid` and `Voxel` leads to a few important usage patterns:

- use the grid for local lookup and summary questions
- use the voxel for cell-specific state and extensions
- treat boundary voxels as the place where cross-grid behavior becomes visible
- avoid holding assumptions about pooled object lifetime across resets

## Read This Next

- [GlobalGridManager](GlobalGridManager) for world-level coordination
- [Scan Cells and Query Flow](Scan-Cells-and-Query-Flow) for how occupancy indexing builds on grid and voxel state
- [GridTracer and Coverage](GridTracer-and-Coverage) for how world-space regions map back onto grids and voxels

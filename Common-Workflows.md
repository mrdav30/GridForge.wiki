# Common Workflows

This page is a task-oriented companion to [Getting Started](Getting-Started) and [Core Concepts](Core-Concepts). Instead of explaining the vocabulary, it focuses on the things you are most likely to do in real code.

The examples here are intentionally small and practical. They are designed to show the intended flow, not to be a full application architecture.

Unless a snippet shows setup explicitly, assume you have already called `GlobalGridManager.Setup()` and already have a valid `VoxelGrid` named `grid`.

## Workflow 1: Create A Grid And Keep A Handle To It

Use this when you want to bring a grid online and inspect or reuse the allocated `VoxelGrid`.

```csharp
using System;
using FixedMathSharp;
using GridForge.Configuration;
using GridForge.Grids;

GlobalGridManager.Setup();

GridConfiguration config = new GridConfiguration(
    new Vector3d(-10, 0, -10),
    new Vector3d(10, 0, 10),
    scanCellSize: 8);

if (!GlobalGridManager.TryAddGrid(config, out ushort gridIndex))
    throw new InvalidOperationException("Could not add grid.");

VoxelGrid grid = GlobalGridManager.ActiveGrids[gridIndex];

Console.WriteLine($"Grid {grid.GlobalIndex}");
Console.WriteLine($"Bounds: {grid.BoundsMin} -> {grid.BoundsMax}");
Console.WriteLine($"Voxel dimensions: {grid.Width} x {grid.Height} x {grid.Length}");
```

Use this pattern when:

- you are setting up a level or simulation chunk
- you need to hold onto the grid instance for repeated local work
- you want to inspect bounds, dimensions, or scan-cell settings after registration

## Workflow 2: Resolve World Space Into A Grid And Voxel

Use this when your gameplay or simulation logic starts with a world-space position.

```csharp
using System;
using FixedMathSharp;
using GridForge.Grids;

Vector3d position = new Vector3d(2, 0, -3);

if (GlobalGridManager.TryGetGridAndVoxel(position, out VoxelGrid grid, out Voxel voxel))
{
    Console.WriteLine($"Grid: {grid.GlobalIndex}");
    Console.WriteLine($"Local voxel index: {voxel.Index}");
    Console.WriteLine($"World position: {voxel.WorldPosition}");
    Console.WriteLine($"Blocked: {voxel.IsBlocked}");
    Console.WriteLine($"Occupied: {voxel.IsOccupied}");
}
```

Choose the lookup based on what you need:

- `TryGetGrid(...)` if only the grid matters
- `TryGetVoxel(...)` if only the voxel matters
- `TryGetGridAndVoxel(...)` if you need both

## Workflow 3: Move Between World Space And Grid-Local Coordinates

Use this when you already know the grid and want deterministic local indexing.

```csharp
using System;
using FixedMathSharp;
using GridForge.Grids;
using GridForge.Spatial;

Vector3d worldPosition = new Vector3d(1.25, 0, 3.75);

if (grid.TryGetVoxelIndex(worldPosition, out VoxelIndex index))
{
    Console.WriteLine(index);

    Vector3d snappedDown = grid.FloorToGrid(worldPosition);
    Vector3d snappedUp = grid.CeilToGrid(worldPosition);

    Console.WriteLine($"Floor: {snappedDown}");
    Console.WriteLine($"Ceil: {snappedUp}");
}
```

This is especially useful when:

- you need stable integer coordinates for storage or comparisons
- you are debugging snapping behavior
- you want to precompute or cache local voxel indices inside one known grid

## Workflow 4: Register Occupants And Scan For Nearby Results

Use this when you want to place dynamic entities into the grid and query them by radius.

```csharp
using System;
using FixedMathSharp;
using GridForge.Grids;
using GridForge.Spatial;
using SwiftCollections;

public sealed class UnitOccupant : IVoxelOccupant
{
    public Guid GlobalId { get; } = Guid.NewGuid();
    public Vector3d Position { get; set; }
    public byte OccupantGroupId { get; }
    public SwiftDictionary<GlobalVoxelIndex, int> OccupyingIndexMap { get; } = new SwiftDictionary<GlobalVoxelIndex, int>();

    public UnitOccupant(Vector3d position, byte occupantGroupId)
    {
        Position = position;
        OccupantGroupId = occupantGroupId;
    }

    public void SetOccupancy(GlobalVoxelIndex occupyingIndex, int ticket)
    {
        OccupyingIndexMap[occupyingIndex] = ticket;
    }

    public void RemoveOccupancy(GlobalVoxelIndex occupyingIndex)
    {
        OccupyingIndexMap.Remove(occupyingIndex);
    }
}

UnitOccupant ally = new UnitOccupant(new Vector3d(1, 0, 1), occupantGroupId: 1);
UnitOccupant enemy = new UnitOccupant(new Vector3d(3, 0, 3), occupantGroupId: 2);

grid.TryAddVoxelOccupant(ally);
grid.TryAddVoxelOccupant(enemy);

foreach (IVoxelOccupant occupant in GridScanManager.ScanRadius(new Vector3d(0, 0, 0), (Fixed64)5))
{
    Console.WriteLine($"{occupant.GlobalId} at {occupant.Position}");
}
```

Useful variants:

- `GridOccupantManager.TryRegister(occupant)` when the occupant should resolve its voxel from `occupant.Position`
- `grid.TryAddVoxelOccupant(voxel.Index, occupant)` when you already know the local target voxel
- `grid.TryRemoveVoxelOccupant(occupant)` when cleaning up or moving an occupant

## Workflow 5: Filter Occupant Queries By Group Or Predicate

Use this when a raw radius scan is too broad.

This snippet assumes `enemy` is a previously created occupant reference, such as the one from workflow 4.

```csharp
using System;
using FixedMathSharp;
using GridForge.Grids;
using GridForge.Spatial;

Vector3d scanCenter = new Vector3d(0, 0, 0);
Fixed64 scanRadius = (Fixed64)6;

foreach (IVoxelOccupant occupant in GridScanManager.ScanRadius(
    scanCenter,
    scanRadius,
    groupCondition: groupId => groupId == 2))
{
    Console.WriteLine($"Enemy in range: {occupant.Position}");
}

foreach (IVoxelOccupant occupant in grid.GetConditionalOccupants(
    new Vector3d(3, 0, 3),
    occupantCondition: candidate => ReferenceEquals(candidate, enemy)))
{
    Console.WriteLine($"Exact match at voxel: {occupant.Position}");
}
```

This is a good fit when:

- group ids represent teams, factions, or sensor channels
- you want a precise occupant filter without re-querying the entire grid manually
- you already know the voxel or position and want just its matching occupants

## Workflow 6: Apply And Remove A Bounds-Based Blocker

Use this when a world-space area should block one or more voxels.

```csharp
using System;
using FixedMathSharp;
using GridForge.Blockers;
using GridForge.Grids;

BoundingArea blockedArea = new BoundingArea(
    new Vector3d(1, 0, 1),
    new Vector3d(3, 0, 3));

BoundsBlocker blocker = new BoundsBlocker(blockedArea);

blocker.ApplyBlockage();

if (grid.TryGetVoxel(new Vector3d(2, 0, 2), out Voxel blockedVoxel))
    Console.WriteLine(blockedVoxel.IsBlocked);

blocker.RemoveBlockage();
```

Use a blocker when:

- you want world-space authoring instead of manual per-voxel obstacle updates
- the affected area may span multiple grids
- you need to remove exactly the obstacle state introduced by that blocker later

## Workflow 7: Trace Covered Voxels For Custom Processing

Use this when you want to apply your own logic across every voxel touched by a region.

```csharp
using System;
using FixedMathSharp;
using GridForge.Utility;
using GridForge.Grids;

Vector3d areaMin = new Vector3d(-2, 0, -2);
Vector3d areaMax = new Vector3d(2, 0, 2);

foreach (var covered in GridTracer.GetCoveredVoxels(areaMin, areaMax))
{
    Console.WriteLine($"Grid {covered.Grid.GlobalIndex}");

    foreach (Voxel voxel in covered.Voxels)
    {
        Console.WriteLine($"  {voxel.Index} -> {voxel.WorldPosition}");
    }
}
```

Important note:

- Consume each `GridVoxelSet` immediately inside the enumeration. The `Voxels` list is backed by pooled storage and should be treated as transient query data.

This pattern is useful for:

- custom gameplay effects
- editor tooling
- diagnostics and debug visualization
- one-off bulk operations that do not map cleanly to blockers

## Workflow 8: Attach Typed Metadata With A Partition

Use this when a voxel needs custom domain-specific data or behavior.

```csharp
using System;
using FixedMathSharp;
using GridForge.Grids;
using GridForge.Spatial;

public sealed class TerrainPartition : IVoxelPartition
{
    public GlobalVoxelIndex GlobalIndex { get; private set; }
    public string TerrainType { get; }

    public TerrainPartition(string terrainType)
    {
        TerrainType = terrainType;
    }

    public void SetParentIndex(GlobalVoxelIndex parentVoxelIndex)
    {
        GlobalIndex = parentVoxelIndex;
    }

    public void OnAddToVoxel(Voxel voxel) { }

    public void OnRemoveFromVoxel(Voxel voxel) { }
}

if (grid.TryGetVoxel(new Vector3d(0, 0, 0), out Voxel voxel))
{
    TerrainPartition terrain = new TerrainPartition("Road");

    voxel.TryAddPartition(terrain);

    if (voxel.TryGetPartition<TerrainPartition>(out TerrainPartition stored))
        Console.WriteLine(stored.TerrainType);

    voxel.TryRemovePartition<TerrainPartition>();
}
```

Important partition rules:

- partitions are keyed by exact concrete type
- a voxel can hold one partition per concrete type
- `SetParentIndex(...)` is called when the partition is attached
- `OnAddToVoxel(...)` and `OnRemoveFromVoxel(...)` are the lifecycle hooks for custom behavior

## Workflow 9: Reset State Cleanly In Tests Or Tools

Use this when each scenario needs a clean global world.

```csharp
using GridForge.Grids;

GlobalGridManager.Reset();
GlobalGridManager.Setup();
```

If you need to change the setup configuration, use the fully inactive reset:

```csharp
using FixedMathSharp;
using GridForge.Grids;

GlobalGridManager.Reset(deactivate: true);
GlobalGridManager.Setup((Fixed64)0.5, spatialGridCellSize: 64);
```

This pattern matters most in:

- automated tests
- editor tooling
- simulation harnesses
- benchmark scenarios

## Picking The Right Workflow

As a quick rule of thumb:

- Start with world positions when your application logic is world-driven.
- Drop to `VoxelIndex` when you are already working inside a known grid.
- Use blockers for region-based obstacle authoring.
- Use occupants for dynamic entities that need scan queries.
- Use partitions when you want typed voxel metadata without changing core library types.
- Use `GridTracer` when you need custom bulk logic over covered cells.

## Where To Go Next

- [Getting Started](Getting-Started) for the shortest first-run path
- [Core Concepts](Core-Concepts) for the conceptual model behind these recipes
- [Architecture Overview](Architecture-Overview) for subsystem responsibilities
- [Blockers and Obstacles](Blockers-and-Obstacles) and [Occupants and Partitions](Occupants-and-Partitions) once those deeper pages are drafted

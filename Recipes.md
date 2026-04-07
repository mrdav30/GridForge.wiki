# Recipes

This page collects end-to-end patterns built from the rest of the wiki. The goal is not to show every API, but to show how the pieces fit together in realistic workflows.

If you need the basic setup steps first, start with [Getting Started](Getting-Started). If you need subsystem detail while reading a recipe, jump to the linked deep-dive pages from [Home](Home).

## Recipe 1: Team-Aware Proximity Queries

Use this when units or agents need to find nearby occupants by team, faction, or sensor group.

Assume `UnitOccupant` is your own `IVoxelOccupant` implementation, similar to the example in [Common Workflows](Common-Workflows).

That implementation now only needs `GlobalId`, `Position`, and `OccupantGroupId`; GridForge owns the voxel/ticket bookkeeping internally.

```csharp
using System.Linq;
using FixedMathSharp;
using GridForge.Grids;
using GridForge.Spatial;

GlobalGridManager.Setup();

GlobalGridManager.TryAddGrid(
    new GridForge.Configuration.GridConfiguration(
        new Vector3d(0, 0, 0),
        new Vector3d(32, 0, 32)),
    out ushort gridIndex);

VoxelGrid grid = GlobalGridManager.ActiveGrids[gridIndex];

UnitOccupant ally = new UnitOccupant(new Vector3d(10, 0, 10), 1);
UnitOccupant enemyA = new UnitOccupant(new Vector3d(12, 0, 10), 2);
UnitOccupant enemyB = new UnitOccupant(new Vector3d(16, 0, 14), 2);

GridOccupantManager.TryRegister(ally);
GridOccupantManager.TryRegister(enemyA);
GridOccupantManager.TryRegister(enemyB);

IVoxelOccupant[] enemiesInRange = GridScanManager.ScanRadius(
    ally.Position,
    (Fixed64)6,
    groupCondition: groupId => groupId == 2)
    .ToArray();
```

Why this pattern works:

- occupancy is registered once and then queryable through scan cells
- `OccupantGroupId` keeps filtering cheap
- the scan stays world-space driven instead of manually inspecting nearby voxels

## Recipe 2: Author A Structure Footprint That Survives Grid Streaming

Use this when a building, hazard, or placed object should block a world-space footprint across one or more grids.

```csharp
using FixedMathSharp;
using GridForge.Blockers;

BoundingArea footprint = new BoundingArea(
    new Vector3d(40, 0, 40),
    new Vector3d(48, 0, 48));

BoundsBlocker structureBlocker = new BoundsBlocker(
    footprint,
    cacheCoveredVoxels: true);

structureBlocker.ApplyBlockage();

// Later, when the structure is removed:
structureBlocker.RemoveBlockage();
```

Why this pattern works:

- the blocker translates bounds into obstacle state for you
- the same footprint can span multiple grids safely
- active blockers can reapply when overlapping grids load or unload later
- cached covered voxels make repeated remove and reapply flows cheaper when the blocker is long-lived

Related pages:

- [Blockers and Obstacles](Blockers-and-Obstacles)
- [GridTracer and Coverage](GridTracer-and-Coverage)

## Recipe 3: Paint Terrain Metadata Across A Region

Use this when you want to tag voxels with domain-specific metadata, such as roads, swamp, safe zones, or build permissions.

```csharp
using FixedMathSharp;
using GridForge;
using GridForge.Grids;
using GridForge.Spatial;
using GridForge.Utility;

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

Vector3d roadMin = new Vector3d(4, 0, 4);
Vector3d roadMax = new Vector3d(12, 0, 6);

foreach (GridVoxelSet covered in GridTracer.GetCoveredVoxels(roadMin, roadMax))
{
    foreach (Voxel voxel in covered.Voxels)
        voxel.TryAddPartition(new TerrainPartition("Road"));
}
```

Important note:

- consume `GridTracer` results immediately inside the enumeration because the underlying collections are pooled

Why this pattern works:

- partitions keep terrain metadata voxel-local
- the tracer gives you consistent snapped coverage across grid boundaries
- the pattern is easy to adapt for lane painting, zone tagging, or map import passes

## Recipe 4: Apply A Custom Area Effect Without Adding A New Manager

Use this when you need a one-off gameplay or simulation effect over a covered region.

```csharp
using FixedMathSharp;
using GridForge;
using GridForge.Grids;
using GridForge.Utility;

Vector3d areaMin = new Vector3d(20, 0, 20);
Vector3d areaMax = new Vector3d(24, 0, 24);

foreach (GridVoxelSet covered in GridTracer.GetCoveredVoxels(areaMin, areaMax))
{
    foreach (Voxel voxel in covered.Voxels)
    {
        if (voxel.IsBlocked)
            continue;

        // Apply your own effect here:
        // heat map tagging, influence propagation, visibility stamps, etc.
    }
}
```

Reach for this pattern when:

- the logic is bulk-oriented but not general enough to deserve a new core subsystem
- you need exact covered voxels rather than scan-based occupant queries
- the effect should work the same way across one grid or many grids

## Recipe 5: Bootstrap And Tear Down A Chunked Server-Side World

Use this when a server or simulation harness needs to load several grids, run logic, then unload cleanly.

```csharp
using System.Collections.Generic;
using FixedMathSharp;
using GridForge.Configuration;
using GridForge.Grids;

GlobalGridManager.Setup();

List<ushort> loadedChunks = new List<ushort>();

GridConfiguration[] chunkConfigs =
{
    new GridConfiguration(new Vector3d(0, 0, 0), new Vector3d(31, 0, 31)),
    new GridConfiguration(new Vector3d(32, 0, 0), new Vector3d(63, 0, 31)),
    new GridConfiguration(new Vector3d(0, 0, 32), new Vector3d(31, 0, 63))
};

foreach (GridConfiguration config in chunkConfigs)
{
    if (GlobalGridManager.TryAddGrid(config, out ushort gridIndex))
        loadedChunks.Add(gridIndex);
}

// Run your simulation tick logic here.

for (int i = loadedChunks.Count - 1; i >= 0; i--)
    GlobalGridManager.TryRemoveGrid(loadedChunks[i]);

GlobalGridManager.Reset(deactivate: true);
```

Why this pattern works:

- global setup and teardown are explicit
- chunk handles are tracked so removal is deterministic
- the final inactive reset prevents state bleed into the next run

## Recipe 6: Build A Deterministic Test Scenario

Use this when a test needs a custom voxel size or a tightly controlled world boundary.

```csharp
using FixedMathSharp;
using GridForge.Configuration;
using GridForge.Grids;

GlobalGridManager.Reset(deactivate: true);
GlobalGridManager.Setup((Fixed64)0.5, spatialGridCellSize: 64);

try
{
    GridConfiguration config = new GridConfiguration(
        new Vector3d(-2, 0, -2),
        new Vector3d(2, 0, 2),
        scanCellSize: 4);

    GlobalGridManager.TryAddGrid(config, out ushort gridIndex);
    VoxelGrid grid = GlobalGridManager.ActiveGrids[gridIndex];

    // Run assertions here.
}
finally
{
    GlobalGridManager.Reset(deactivate: true);
    GlobalGridManager.Setup();
}
```

Why this pattern works:

- it makes setup-wide assumptions explicit
- it restores the default world after the custom scenario
- it matches the same global-state hygiene the existing test suite relies on

## Where To Go Next

- [Common Workflows](Common-Workflows) for smaller API-focused examples
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting) for the failure modes most likely to show up while using these patterns
- [Testing and Benchmarking](Testing-and-Benchmarking) if you are validating a new recipe-shaped subsystem change

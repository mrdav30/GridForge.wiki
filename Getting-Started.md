# Getting Started

This page is the shortest reliable path from package install to your first successful grid lookup. It is intentionally practical and sticks to the default workflow before branching into blockers, occupants, partitions, or deeper architecture details.

## Before You Start

Keep these rules in mind before writing any code:

- `GlobalGridManager` is static, shared, and process-wide.
- Call `GlobalGridManager.Setup()` before adding or querying grids.
- Call `GlobalGridManager.Reset()` when you need a clean world, especially in tests and tools.
- `GridConfiguration` snaps bounds to the configured voxel size.
- Core grid math uses `FixedMathSharp` types such as `Fixed64` and `Vector3d`.

## Install The Package

```bash
dotnet add package GridForge
```

GridForge brings in its core math and collection dependencies through NuGet, so you do not need to wire those up manually in a normal .NET project.

## Minimal Namespaces

Most first-use examples will start with these imports:

```csharp
using System;
using FixedMathSharp;
using GridForge;
using GridForge.Configuration;
using GridForge.Grids;
using SwiftCollections.Diagnostics;
```

## 1. Initialize GridForge

The global manager must be initialized before you add a grid or ask for any spatial lookup.

```csharp
GlobalGridManager.Setup();
```

This uses the library defaults:

- Voxel size: `1`
- Spatial hash cell size: `50`

If you are experimenting or writing tests, it is fine to call `Reset()` between runs to clear state.

## 2. Create Your First Grid

`GridConfiguration` defines the world-space bounds of the grid plus the scan-cell size used for scan overlays.

```csharp
GridConfiguration config = new GridConfiguration(
    new Vector3d(-10, 0, -10),
    new Vector3d(10, 0, 10));

if (!GlobalGridManager.TryAddGrid(config, out ushort gridIndex))
    throw new InvalidOperationException("Failed to add grid.");

VoxelGrid grid = GlobalGridManager.ActiveGrids[gridIndex];

Console.WriteLine($"Grid {grid.GlobalIndex}");
Console.WriteLine($"Bounds: {grid.BoundsMin} -> {grid.BoundsMax}");
Console.WriteLine($"Dimensions: {grid.Width} x {grid.Height} x {grid.Length}");
```

Notes:

- Bounds are inclusive. With a voxel size of `1`, a grid from `-10` to `10` spans `21` voxels on that axis.
- The default `scanCellSize` is `8`, and it is measured in voxels, not world units.
- `GridConfiguration` snaps incoming bounds to the active voxel size.

## 3. Resolve A Grid And Voxel From World Space

Once a grid is registered, the most common runtime lookup is resolving a world position into both the containing grid and the voxel at that position.

```csharp
Vector3d queryPosition = new Vector3d(2, 0, -3);

if (GlobalGridManager.TryGetGridAndVoxel(queryPosition, out VoxelGrid resolvedGrid, out Voxel voxel))
{
    Console.WriteLine($"Grid: {resolvedGrid.GlobalIndex}");
    Console.WriteLine($"Voxel index: {voxel.Index}");
    Console.WriteLine($"Voxel world position: {voxel.WorldPosition}");
    Console.WriteLine($"Blocked: {voxel.IsBlocked}");
    Console.WriteLine($"Occupied: {voxel.IsOccupied}");
}
```

Use these helpers based on what you need:

- `GlobalGridManager.TryGetGrid(...)` when you only need the containing grid
- `GlobalGridManager.TryGetVoxel(...)` when you only need the voxel
- `GlobalGridManager.TryGetGridAndVoxel(...)` when you need both in one lookup

## 4. Customize Voxel And Scan Granularity Later

The defaults are a good starting point. When you need finer spatial resolution, configure voxel size up front and then create grids against that setup.

```csharp
GlobalGridManager.Reset(deactivate: true);
GlobalGridManager.Setup((Fixed64)0.5, spatialGridCellSize: 64);

GridConfiguration fineGrid = new GridConfiguration(
    new Vector3d(-4, 0, -4),
    new Vector3d(4, 0, 4),
    scanCellSize: 4);
```

Practical rule of thumb:

- Voxel size controls world-space precision.
- Scan cell size controls how many voxels are grouped together for scan queries.

Start with defaults unless you already know why you need different values.

## 5. Configure Logging When You Need Visibility

GridForge logging is routed through `GridForgeLogger`. By default, the library emits `Warning` and `Error` level messages.

```csharp
GridForgeLogger.MinimumLevel = DiagnosticLevel.Info;

GridForgeLogger.LogHandler = (level, message, source) =>
{
    Console.WriteLine($"{level} [{source}] {message}");
};
```

Useful options:

- Set `MinimumLevel` to `DiagnosticLevel.Error` for quieter test output.
- Set `MinimumLevel` to `DiagnosticLevel.None` to disable logging.
- Assign `null` back to `LogHandler` to restore the default handler.

## 6. Reset Global State Explicitly

Because GridForge uses shared global state, cleanup should be deliberate.

```csharp
GlobalGridManager.Reset(); // Clears registered grids but leaves the manager active
GlobalGridManager.Reset(deactivate: true); // Clears state and marks the manager inactive
```

For test suites, the safest pattern is:

1. `Setup()` before the test or fixture starts
2. Add the grids needed for that scenario
3. `Reset()` when the scenario finishes

## Common Early Mistakes

- Forgetting to call `GlobalGridManager.Setup()` before `TryAddGrid(...)` or a lookup method
- Forgetting that bounds are snapped to voxel size
- Treating `scanCellSize` as a world-unit measurement instead of a voxel count
- Reusing global state across tests without a matching `Reset()`
- Using `TryGetGrid(...)` when you actually need `TryGetGridAndVoxel(...)`

## Where To Go Next

- [Home](Home) for the project-wide mental model and phased documentation plan
- [Core Concepts](Core-Concepts) for the vocabulary of grids, voxels, scan cells, blockers, occupants, and partitions
- [Common Workflows](Common-Workflows) for task-oriented examples beyond the first grid
- [Architecture Overview](Architecture-Overview) when you want to understand where behavior lives in the codebase

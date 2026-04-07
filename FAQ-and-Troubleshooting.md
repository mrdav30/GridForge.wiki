# FAQ and Troubleshooting

This page is the fast answer sheet for the most common GridForge questions and failure modes.

When behavior looks surprising, the answer is usually one of these:

- global setup was skipped or leaked across runs
- bounds were snapped differently than expected
- pooled state was retained too long
- a blocker, occupant, or partition was used for the wrong job

## Why Does `TryAddGrid(...)` Return `false`?

The most common causes are:

- `GlobalGridManager.Setup()` was never called
- a grid with the same snapped bounds is already registered
- the bounds were invalid after normalization
- the global manager has hit capacity

First checks:

1. make sure the world is active
2. inspect the final snapped bounds, not just the raw inputs
3. verify you are not accidentally re-adding the same configuration twice

## Why Does A Position That Looks In Bounds Fail To Resolve To A Grid Or Voxel?

Usually one of these is happening:

- the position is outside the snapped bounds, not the original unsnapped bounds
- the grid was never registered
- the voxel size used during setup is not the one you think it is
- the position is just outside an inclusive max boundary due to your own conversion logic

Best debugging path:

1. log the active `VoxelSize`
2. inspect `grid.BoundsMin` and `grid.BoundsMax`
3. compare the queried position against the snapped bounds directly
4. use `TryGetGridAndVoxel(...)` instead of splitting the lookup manually while debugging

## Why Does The Exact Max Bound Still Resolve To A Voxel?

Because GridForge treats snapped max bounds as inclusive.

That is intentional and matches the dimension formula used when a grid is created. If you are expecting half-open bounds, adjust your surrounding application logic instead of assuming the grid itself uses that convention.

## Why Can’t I Register An Occupant?

The add path can fail when:

- the occupant is `null`
- the target voxel is blocked
- the target voxel is already full
- the occupant is already registered to that same voxel identity
- the voxel or scan cell could not be resolved

The most common practical cause is vacancy: blocked voxels are not considered available for normal occupant registration.

Related page:

- [Occupants and Partitions](Occupants-and-Partitions)

## Why Did Removing One Blocker Not Unblock The Voxel?

Because obstacle state stacks by token.

A voxel can stay blocked if:

- another blocker still covers it
- some other obstacle token was applied directly

Think of blockers as contributors to obstacle state, not as the entire state themselves.

Related page:

- [Blockers and Obstacles](Blockers-and-Obstacles)

## Why Do Tests Or Tools Interfere With Each Other?

Because `GlobalGridManager` is shared process-wide state.

Safe pattern:

- call `Setup()` before the scenario
- call `Reset()` when the scenario ends
- use `Reset(deactivate: true)` when changing setup-wide values like voxel size
- restore defaults before the next scenario begins

If a test changes voxel size and forgets to restore the default world, later tests can fail in ways that look unrelated.

## Why Did A Stored `GlobalVoxelIndex` Stop Resolving Later?

Treat `GlobalVoxelIndex` as a runtime identity that should be revalidated, especially after:

- grid removal
- global reset
- streamed unload and reload cycles

If the referenced grid instance is gone or has been replaced by a different runtime allocation, resolution can legitimately fail later.

## Can I Hold Onto Tracer Or Query Results?

Usually, no.

Many query paths use pooled collections internally. The safest rule is:

- consume results immediately
- copy what you need into your own owned data structure if it must survive past the immediate operation

This is especially important with tracer coverage flows.

## Should This Be An Occupant Or A Partition?

Use an occupant when the thing is:

- dynamic
- queryable through scans
- grouped or filtered at runtime
- expected to move or deregister

Use a partition when the thing is:

- voxel-local metadata or behavior
- retrieved directly from the voxel
- not part of scan results

If you are inventing a fake entity just to tag a voxel, that usually wants to be a partition.

## Why Is The Logger So Quiet?

Because `GridForgeLogger.MinimumLevel` defaults to `Warning`.

That means info logs are suppressed unless you opt in explicitly:

```csharp
using GridForge;
using SwiftCollections.Diagnostics;

GridForgeLogger.MinimumLevel = DiagnosticLevel.Info;
```

If logging is set to `DiagnosticLevel.None`, all logger output is disabled.

Related page:

- [Diagnostics and Logging](Diagnostics-and-Logging)

## When Should I Use `Reset()` Vs `Reset(deactivate: true)`?

Use `Reset()` when:

- you want to clear the current world but keep the manager active

Use `Reset(deactivate: true)` when:

- you want a full teardown
- you are about to call `Setup(...)` with different global parameters
- you want to guarantee the next run starts from an inactive state

## Quick Troubleshooting Checklist

When something feels off, check these in order:

1. Was `GlobalGridManager.Setup()` called exactly when you think it was?
2. What are the snapped bounds after `GridConfiguration` normalization?
3. Is the current `VoxelSize` the same one the scenario was designed for?
4. Is the voxel blocked, occupied, or both?
5. Are you holding pooled data past the immediate operation?
6. Did a previous test, benchmark, or tool run leave global state behind?

## Where To Go Next

- [Getting Started](Getting-Started) for the shortest correct setup path
- [Core Concepts](Core-Concepts) for the vocabulary behind these answers
- [Recipes](Recipes) for end-to-end usage patterns
- [Determinism, Snapping, and Pooling](Determinism-Snapping-and-Pooling) for the core invariants behind many of these issues

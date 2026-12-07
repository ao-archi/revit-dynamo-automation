# Center room tags

Moves every room's location point and its tag to the room's true centre, in the active view or in every plan view, verifying each point is inside the room.

**Time saved:** Room tags dropped wherever someone clicked during modelling used to be dragged to the middle of each room before issue. Now a 200-room project is done in a few seconds, in one Undo step.

Write-up on the website: [https://aoarchi.studio/automations/center-room-tags/](https://aoarchi.studio/automations/center-room-tags/)

## Files

- `Center_Rooms_and_Tags.dyn`

## Run it

1. Open a plan view (or turn on Every plan view).
2. Run the graph. One Undo reverses the whole batch.

Every graph opens in Dynamo Player with the inputs below. Try it on a copy of the model first.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Every plan view | `false` | On: every plan view in the project. Off: the active view only. |
| Debug log | `false` | On: adds per-view tag counts to the report. |

## Changes in this version

- ElementId reads go through _id_int (4 lines): ElementId.Value first, IntegerValue only as a fallback.
- Imports System, so the first way of resolving Room and RoomTag works (it raised a NameError that the fallback hid).
- Both switches are Dynamo Player inputs with their own names (both were labelled Whole Document); Debug log is off by default.

## How it works

### Introduction

A Dynamo graph that centres every room tag and every room's Location point to the room's true geometric centre, for one or all plan views in the project. The script handles both modern `IndependentTag` and legacy `RoomTag` and works in a single transaction so a stray Ctrl+Z reverts the whole batch.

The use case is the documentation hand-off: a project where room tags were dropped during modelling and the tag leader or position is wherever the user clicked, not at the room's centre. The script is faster than manually moving each tag (especially on a 200-room project) and produces consistent results, which makes the tag layout predictable for reviewers.

The interesting parts of the script are not the moves themselves (two assignments) but the two real-world problems they trigger. First, finding a "true" centre that survives Revit's geometry quirks. Second, getting the tag to actually stay at that point - Revit's leaderless-tag placement check is a 3D solid-volume test stricter than `IsPointInRoom`, so a point that the boundary check accepts can still be rejected by the tag setter.

### Inputs

| Input | Required | Purpose |
|---|---|---|
| `IN[0]` Scope | No (default `False`) | `True` = every plan view in the project. `False` = the active plan view only. |
| `IN[1]` Debug | No (default `False`) | `True` = per-view tag-collection stats in `OUT.warnings` (independent-tag count, room-tag count, sample host IDs). |

The output is a dict: `{"moved_rooms": [...], "moved_tags": [...], "skipped": [...], "errors": [...], "warnings": [...]}`. The last warning is always the run summary: `{n} rooms moved, {n} tags centred, {n} skipped, {n} errors`.

The script requires a plan view to run. If `IN[0] = False` and the active view is not a plan, or if no UI is available, the script emits a warning and exits with no work done.


### The Type Resolution Problem

`Room` and `RoomTag` live in the `Autodesk.Revit.Architecture` namespace, not the main `Autodesk.Revit.DB` namespace. IronPython 3 (the Python runtime Dynamo 2025 uses) is built on pythonnet, which has known issues importing sub-namespaces of .NET assemblies (pythonnet #516, #800, #1417) - the runtime errors with `Autodesk.Revit is not a package`.

The script side-steps the issue by reflecting on the RevitAPI DLL directly. `_resolve_type` tries `System.Type.GetType("Autodesk.Revit.Architecture.Room, RevitAPI")` first, then falls back to `clr.AddReference("RevitAPI").GetType("Autodesk.Revit.Architecture.Room")`. If both fail, the type is left as `None` and the script falls back to comparing class names by string - a slower but functional fallback.

The first warning emitted on every run tells you which path worked: `Type resolution: Room=loaded, RoomTag=loaded.` if reflection succeeded, or `Type resolution: Room=fallback, RoomTag=fallback.` if not.

### The Two Center-Finding Strategies Worth Knowing

**Triangulation of Revit's own solid.** The script uses `SpatialElementGeometryCalculator.CalculateSpatialElementGeometry(room).GetGeometry()` to get the room's actual solid, then walks the horizontal faces and finds the largest triangle in the mesh. The largest-triangle-centroid heuristic works because in any valid triangulation of a polygon (with or without holes), the largest triangle is a real non-degenerate region that is guaranteed to lie strictly inside the shape, so its centroid is always inside. This handles separation lines, holes, curved walls, and disjoint boundary loops correctly because it uses the same boundary/boolean engine Revit itself uses.

**Pole of inaccessibility.** For rooms where the solid geometry isn't available, the script falls back to a coarse-to-fine grid search for the point inside the polygon farthest from any edge (Mapbox's polylabel algorithm). The result is then inset by 0.5 ft toward the room's user-placed Location point. The inset exists because Revit's leaderless-tag placement check is a 3D solid-volume test stricter than `IsPointInRoom` - a point that passes the 2D boundary check can still be rejected if it lands within the tag's visual footprint (~0.3-0.5 ft) of a wall. Pulling the point toward the room's interior by 0.5 ft gives the check enough margin.

### The Three Tag-Placement Strategies

The script's `TagHeadPosition = point` is the first thing it tries for every tag. It works for the common case. The other two are fallbacks for when Revit rejects the assignment.

When `TagHeadPosition = point` throws, the script switches to a **pinned leader**: it enables `tag.HasLeader`, pins both the leader end AND the leader elbow to a point known to be inside the host's 3D solid (the room's own `Location.Point` or the bbox midpoint), then sets the tag head to the computed centre. The leader is zero-length and barely visible in the rendered view. This is what production RoomTag tools (like Rhythm's `RoomTag.cs`) do for the same problem.

The third strategy - **anchor-only** - sets the tag head to the safe anchor itself, not the centre, when even the pinned-leader API path doesn't apply cleanly. It's a last-resort fallback that still leaves the tag inside the room and on the host, just not at the geometric centre.

Each strategy emits a different warning when used, so a quick read of the warnings tells you how many tags needed the fallback and which rooms they were in. The script reports nothing if the leaderless path worked for every tag.

### Why Both Room and Tag Move

The script moves both the room's `Location.Point` and the tag's `TagHeadPosition` for the same room. The two are separate Revit concepts - the room's Location is the room's "anchor" point used in schedules and area calculations, and the tag is the visual annotation. In the modelling workflow they often drift apart, and a centred tag with a stale room location makes the room data (areas, adjacency) harder to reason about. Moving both keeps them in sync.

The script also handles the modern vs legacy tag split. Modern projects use `IndependentTag`, which can tag any element. Legacy projects use the category-specific `RoomTag`, which only tags rooms. The script's two-pass tag collection iterates both: first `FilteredElementCollector.OfClass(IndependentTag)` filtering to tags whose host is a Room, then a second pass over `OfCategory(OST_RoomTags)` for legacy RoomTags. Each pass is cheap (filtered by view ID) and they are deduplicated by tag ElementId inside the inner loop.

### Performance Notes

Per-room work is dominated by the triangulation path when it succeeds, which is one call to `SpatialElementGeometryCalculator` plus a single mesh walk. For a 200-room project the script runs in a few seconds. The pole-of-inaccessibility fallback is heavier (grid search at escalating density) and only runs when the triangulation path returns nothing. The script warns and moves on if a particular room's geometry is too complex to handle - the worst case is a few skipped rooms out of a few hundred, and the warnings tell you exactly which ones.

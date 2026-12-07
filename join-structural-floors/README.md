# Join structural floors

Joins every touching pair of structural floors in one named transaction, skipping pairs already joined, with the higher floor cutting the lower.

**Time saved:** Joining slabs by hand means Join Geometry and two picks for every touching pair, and finding the pairs first. The graph finds and joins them all in one run, and one Undo reverses it.

Write-up on the website: [https://aoarchi.studio/automations/join-structural-floors/](https://aoarchi.studio/automations/join-structural-floors/)

## Files

- `Join_Structural_Floors.dyn`

## Run it

1. Run the graph; the defaults suit most projects.
2. Test the join order on one pair first: turn Higher floor cuts off if the result is not what you expect.

Every graph opens in Dynamo Player with the inputs below. Try it on a copy of the model first.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Skip pinned | `true` | Leave floors pinned in place alone. |
| Skip grouped | `true` | Leave floors inside groups alone (they cannot be changed outside group edit mode). |
| Detailed log | `false` | Add a line for every pair to the report. |
| Touch tolerance (mm) | `3` | How close two floors must be to count as touching. |
| Higher floor cuts | `true` | Join with the higher floor first, so it cuts the lower one. |
| Grid cell size (mm) | `9000` | Cell size of the spatial pre-filter. 9000 suits most floor plates. |

## Changes in this version

- ElementId reads go through _id_int (1 lines): ElementId.Value first, IntegerValue only as a fallback.
- Runs inside Dynamo: the document comes from DocumentManager (the graph used pyRevit's __revit__, which Dynamo does not have), and Dynamo's open transaction is closed before the script's own.
- Reads its six inputs (the switches were wired in but never read, so the constants always applied).
- Tolerance and grid size are entered in millimetres (3 and 9000) instead of feet.
- Demolished floors are left out by their Phase Demolished parameter (Floor has no IsDemolished property, so the old check never skipped one).

## How it finds the pairs

Revit has one Floors category, so the graph reads each floor's Structural parameter (by name if the built-in parameter is missing) and leaves out demolished floors. Testing every pair would grow with the square of the floor count, so each floor's bounding box is registered in every grid cell it spans, plus one cell around it, and only floors that share a cell are compared. Pairs whose boxes touch, within the tolerance, are joined with `JoinGeometryUtils`.

## Report

The run is one named transaction (Auto Join Structural Floors): one Undo step, and a fatal error part-way rolls back the whole pass. A pair that fails is counted by its reason instead of stopping the run. The Watch node shows the number of structural floors, pairs checked, touching pairs, joins made, pairs already joined and failures by reason, with the time taken, and a line per pair when Detailed log is on.

## Limitations

- **Sloped or shape-edited floors:** the top of the bounding box stands in for the top surface, which is right for flat slabs but can cut sloped ones in the wrong order.
- **Join order:** Revit documents which element cuts the other less clearly for two floors than for a host and an insert, so test the order on one pair first.
- **Scale:** written for tens to low hundreds of floors. For thousands, a sweep along X would avoid tuning the grid size.

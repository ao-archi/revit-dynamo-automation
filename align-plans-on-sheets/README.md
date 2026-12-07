# Align plans across sheets

Moves the plan on each sheet so it sits exactly where the reference sheet's plan sits: every grid, wall and room lands on the same point of every sheet. It works from Revit's own model-to-sheet transforms, so plans with different crop regions, annotation or titles still line up, which Revit's guide grids cannot do.

**Time saved:** nudging each floor plan into place against a guide grid, sheet by sheet, and checking the overlay, is replaced by one run per sheet series.

## Files

- `Align_Plans_Across_Sheets.dyn`

## Run it

1. Set up one sheet as you want every plan placed, such as `100-01`.
2. Manage → Dynamo Player, open `Align_Plans_Across_Sheets.dyn`.
3. Pick the reference sheet from the dropdown, or leave it unpicked with that sheet open.
4. Run with **Preview only** on to see how far each plan would move, then run again with it off.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Reference sheet | none | A dropdown of the project's sheets (by name): the sheet whose plan stays where it is. None picked: the sheet that is open |
| Sheets to align | blank | Sheet numbers, `*` as a wildcard: `100-*`, `101-02`. Blank: the reference sheet's series (`100-01` gives `100-*`) |
| Preview only | `false` | On: report the moves and change nothing |

## How it works

- Each sheet's plan is its floor, ceiling, area or structural plan viewport. Where a sheet holds several (a key plan as well), the largest is used and the result says so.
- The model's origin is projected onto each sheet through the view's model-to-projection transform and the viewport's projection-to-sheet transform (Revit 2022 and later), and the viewport moves by the difference. The run checks the result after Revit regenerates.
- A viewport only ever moves, never scales or turns, so plans at the reference's scale and rotation then overlay exactly, every point of them, whichever point was used. A plan at another scale, or turned differently (true north, a rotated crop), cannot line up and is skipped with the reason.
- Pinned viewports, plans with a split crop region and, in a workshared model, viewports someone else has borrowed are skipped with the reason. Pinned viewports are never unpinned.
- A second run with the same inputs moves nothing.

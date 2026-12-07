# Levels from Excel

Creates, moves and renames a project's levels from one Excel list, so a tower's levels come from a single table and a change of floor-to-floor height moves every level above it in one run. Levels are never deleted: any in the model that are not in the list are reported and left alone.

**Time saved:** setting out a tower's levels by hand in elevation, and moving every level above a changed floor-to-floor height one at a time, is replaced by editing one column and running the graph.

## Files

- `Levels_From_Excel.dyn`
- `levels-example.xlsx`: a 12-storey tower with two basements, named to the BEP (`GROUND LEVEL`, `LEVEL 01`, `BASEMENT 01`), renaming Revit's `Level 1` and `Level 2`

## The workbook

First sheet, a header row, then one row per level, lowest first:

| Column | What it is |
| --- | --- |
| A Level name | The name the level should have |
| B Elevation (mm) | The elevation Revit shows for the level. Leave it blank to work it out from the row above |
| C Floor to floor (mm) | From this level to the next one up. Used when the next row has no elevation |
| D Current name | Optional: an existing level to rename to column A |

Give the first row an elevation and every row a floor-to-floor height, and the elevations follow: change one height and every level above moves on the next run.

## Run it

1. Manage → Dynamo Player, open `Levels_From_Excel.dyn`.
2. Pick the workbook, switch **Preview only** on and run. Read the result.
3. Switch Preview off and run. One Undo reverses the whole run.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Excel level list | `levels-example.xlsx` | The .xlsx file |
| Preview only | `false` | On: report what would change and change nothing |
| Move pinned levels | `false` | On: pinned levels are unpinned, moved and pinned again. Off: they are skipped |
| New levels use the type of | `LEVEL 01` | A dropdown of the project's levels: the levels this run creates take the picked level's type (its level head). Saved as `LEVEL 01`, so a project with that level has it picked already; none picked: Revit's default level type |
| Check BEP level names | `true` | Lists names that break the BEP's level naming |

## How it works

- Rows match existing levels by name (not case sensitive), or by column D for a rename. Renames happen in two steps, so two levels can swap names.
- Elevations are read and written through the level's Elevation parameter, so they are the values Revit shows, measured from the base set in the level type (project base point or survey point). Changes under 0.5 mm are ignored.
- New levels get the picked level's type, the elevation and the name. Revit does not make plan views for levels created this way: use [Views From Excel](../revit-sheet-pipeline/) for those.
- In a workshared model, a level someone else has borrowed, or one changed in central since your last sync, is skipped and listed rather than failing the run.
- A second run with the same list changes nothing.
- The BEP check flags names that are not in capitals, use abbreviations (`L01`, `B1`, `GND`, `ROOF`) or single digits (`LEVEL 1`).

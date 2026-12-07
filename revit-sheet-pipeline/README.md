# Revit sheet pipeline

Three graphs that set up a project's sheets from one Excel sheet list: they create the sheets on the right title block, create a floor plan for each PLAN sheet with its level and view template, and place each plan on its sheet.

**Time saved:** Setting up a sheet set by hand took about half a day of creating sheets, checking title blocks and placing views. With the sheet list exported from the project schedule, it is three graph runs.

Write-up on the website: [https://aoarchi.studio/automations/revit-sheet-pipeline/](https://aoarchi.studio/automations/revit-sheet-pipeline/)

## Files

- `1_Sheets_From_Excel.dyn`
- `2_Views_From_Excel.dyn`
- `3_Views_onto_Sheets.dyn`
- `sheet-list-example.xlsx`

## Run it

1. Export the sheet list to Excel: sheet number in column A, sheet name in column B, no header row (see `sheet-list-example.xlsx`).
2. Run `1_Sheets_From_Excel` with the title block type name. Leave the title block empty once to list the types in the project.
3. Run `2_Views_From_Excel` with the stage whose view templates to use (for example `DD`, for templates named `DD - ...`).
4. Run `3_Views_onto_Sheets`, with a viewport type if you want one other than Revit's default.

Every graph opens in Dynamo Player with the inputs below. Try it on a copy of the model first.

## Inputs

| Graph | Input | Default | What it is |
| --- | --- | --- | --- |
| `1_Sheets_From_Excel.dyn` | Excel sheet list | `.\sheet-list-example.xlsx` | An .xlsx file: sheet number in column A, sheet name in column B, no header row. |
| `1_Sheets_From_Excel.dyn` | Stage | `DD` | Written to each new sheet's Stage parameter, if the sheet has one. |
| `1_Sheets_From_Excel.dyn` | Title block | `(empty)` | The title block type, such as A1 HORIZONTAL. Leave empty to list them. |
| `2_Views_From_Excel.dyn` | Excel sheet list | `.\sheet-list-example.xlsx` | The same sheet list as graph 1. |
| `2_Views_From_Excel.dyn` | Stage | `DD` | Written to VIEW STAGE, and the prefix of the view templates to use (DD - ...). |
| `3_Views_onto_Sheets.dyn` | Excel sheet list | `.\sheet-list-example.xlsx` | The same sheet list as graphs 1 and 2. |
| `3_Views_onto_Sheets.dyn` | Viewport type | `(empty)` | Optional, such as Title w Line. Empty keeps Revit's default. |

## Changes in this version

- ElementId reads go through _id_int (1 lines): ElementId.Value first, IntegerValue only as a fallback.
- Title block: an exact name wins, and a partial name must match one title block only (before, the last of several matches was used silently).
- ElementId reads go through _id_int (2 lines): ElementId.Value first, IntegerValue only as a fallback.
- Viewport type: the graph had a Viewport Type input it never read; it now applies the type to every viewport it places, or says when the type is not found.

## How it works

### Introduction

Three Dynamo graphs that run as a production pipeline for setting up Revit sheets from a project Excel sheet list. The workflow replaces a manual process that previously took half a day of model-view alignment, title block checking, and view placement - and gets it down to a single Excel export plus three graph runs.

The pipeline reads a `.xlsx` sheet list, creates matching `ViewSheet` instances with the correct title block, then auto-generates the plan views and drops them onto the sheets at the title-block centre. The graphs are designed to be run in sequence from DynamoPlayer: each one reads the state of the project and skips anything that already exists, so re-running the whole pipeline is idempotent.

All three graphs are wrapped around a small Python block - the Dynamo nodes just handle file selection and string inputs. The interesting logic (Excel parsing, view-template auto-discovery, level keyword matching, title-block placement) lives in Python.

### Pipeline Overview

The three graphs work as a sequence. Each one assumes the previous step has been run.

### 1. `Sheets_From_Excel` - Sheet creation
Reads the Excel sheet list, validates the title block name, then creates `ViewSheet` instances in the project. Skips sheet numbers that already exist. Sets a project-stage parameter on every created sheet.

### 2. `Views_From_Excel` - View creation
Reads the same Excel sheet list, filters to rows containing `PLAN`, then creates `ViewPlan` instances. Auto-discovers view templates from the project (matching names like `DD - 220 - MASONRY PLAN`) and applies them. Uses a level keyword map to bind each plan to the correct `Level` based on the sheet name.

### 3. `Views_onto_Sheets` - Viewport placement
Reads the same Excel sheet list, looks up the matching sheet and view (which the previous two graphs created), then drops a `Viewport` for each one at the centre of the title block. A 30mm vertical nudge keeps the viewport clear of the title block's own borders.

### Inputs

| Graph | Input | Purpose |
|---|---|---|
| `Sheets_From_Excel` | Excel file path | Sheet list - column A = number, column B = name |
| `Sheets_From_Excel` | Project stage | Sets the `Stage` parameter on each created sheet |
| `Sheets_From_Excel` | Title block name | Filter - e.g. `A1 HORIZONTAL` |
| `Views_From_Excel` | Excel file path | Same sheet list as above |
| `Views_From_Excel` | View stage | Sets `VIEW STAGE` parameter on each created view |
| `Views_onto_Sheets` | Excel file path | Same sheet list as above |
| `Views_onto_Sheets` | Viewport type | Viewport family type - e.g. `VIEWPORT - Presentation` |

The Excel file is the same across all three graphs. The structure is two columns: sheet number and sheet name. No header row.



### Script 1 - `Sheets_From_Excel`

The first graph does two things: reads the sheet list from the Excel file, then creates matching `ViewSheet` instances. The title block lookup is a contains-match (lowercase substring), so partial names work - useful when title blocks have version suffixes.

The interesting detail is the **Excel parser**. Instead of pulling in a dependency on `openpyxl` or `xlrd`, the script reads `.xlsx` as a ZIP archive and parses the underlying XML directly. `.xlsx` files are just ZIPs containing `xl/sharedStrings.xml` and `xl/worksheets/sheet1.xml`. This makes the script zero-dependency - the only stdlib imports are `zipfile` and `xml.etree.ElementTree`, which are both available in IronPython 2.7 inside Dynamo.


### Script 2 - `Views_From_Excel`

The second graph filters the sheet list to plan rows (anything containing `PLAN`), then creates a `ViewPlan` for each one. The two pieces worth noting are the **view template auto-discovery** and the **level keyword map**.

### View template auto-discovery

The script scans the project for view templates and builds a `{prefix: suffix}` map automatically, so it adapts to whatever templates the project already has. A hard-coded fallback map covers the studio's standard prefix list (`200`, `210`, `220`, etc.) for any prefixes the project is missing. Auto-discovered entries win, fallback fills the gaps.


The merge is a one-liner: `{**fallback, **auto}`. Python's dict merge order means auto-discovered entries overwrite the fallback for the same key.

### Level keyword map

Sheet names rarely match a `Level` element exactly. A sheet like `220 - LEVEL 03 - MASONRY PLAN` needs to resolve to the `Level` element called `Level 03`, but a sheet called `UPPER GROUND - MEZZANINE PLAN` needs to resolve to `Level 02 (Mezzanine)`. The level map is a list of `(keyword, level_name)` tuples that the lookup function walks through when it can't find an exact match. Longer keywords go first so the more specific match wins (e.g. `LEVEL 01 (SERVICES)` before `LEVEL 01`).

The lookup tries three strategies in order: exact match against any level in the project, range match (for sheet names like `LEVEL 03 TO LEVEL 05`), and finally a longest-keyword-substring fallback. The first one that hits wins.

The point of the map is that it can be extended per project. The studio's standard floor plate (`GROUND`, `LEVEL 01` through `LEVEL 18`, plus the typical-level aliases and roof variants) lives in the fallback, but a project can add its own special cases at the top of the list and they take priority.

### View stage parameter

Different studios name the same parameter differently. The helper `get_view_stage_param` tries a list of common spellings before falling back to a parameter scan by uppercase name match.


The full script body follows the same pattern: filter, lookup, transaction, create, report.

### Script 3 - `Views_onto_Sheets`

The third graph is the simplest of the three. It loops over the sheet list, looks up the sheet and view by number and name, and drops a `Viewport` at the centre of the sheet's title block. The title block is found by filtering for `OST_TitleBlocks` on the sheet and taking the bounding box centre.

The 30mm vertical nudge (`NUDGE_Y_FT = 30.0 * 0.00328084`) keeps the viewport clear of the title block's own borders. That value is hard-coded - different title block types need different nudges, so this would be a per-project setting in a future version.

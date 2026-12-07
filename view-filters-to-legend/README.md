# View filters to legend

Builds a legend from a view's filters: one colour swatch and one label for each visible filter, matched to the filter's surface or cut pattern colour, in a new Legend view at the same scale.

**Time saved:** A legend for a plan with 6 to 12 filters used to mean drawing a filled region and a text note for every filter and matching each colour by hand, and doing it again whenever a filter changed. Now it is one run per view.

Write-up on the website: [https://aoarchi.studio/automations/view-filters-to-legend/](https://aoarchi.studio/automations/view-filters-to-legend/)

## Files

- `View_Filters_To_Legend.dyn`

## Run it

1. Open the view whose filters you want in the legend.
2. Run the graph and pick that view as the source view. Optionally name the text types for the title and labels.

Every graph opens in Dynamo Player with the inputs below. Try it on a copy of the model first.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Source view | `ao working - filter test` | All views available in the current document. |
| Title text type | `3.5mm Arial Narrow Bold` | A text type name for the title. Created if it is not in the project. |
| Label text type | `Arial Narrow - 2.5mm` | A text type name for the labels. Created if it is not in the project. |

## Changes in this version

- ElementId reads go through _id_int (1 lines): ElementId.Value first, IntegerValue only as a fallback.
- An ElementId input is recognised by its type rather than by its IntegerValue property, which is deprecated.

## How it works

### Introduction

A Dynamo graph that reads the V/G override filters from a source view (or its view template) and auto-builds a matching legend view. For each visible filter, the script places a coloured FilledRegion swatch and a TextNote label, sized to the source view's scale, with a heavy underline below the title. Re-runs clear the previous content so the legend stays in sync with the source view's filters.

The use case is the end of a documentation set: you've finished tuning the floor plans, each plan has 6 to 12 view filters with surface pattern colours, and now you need a legend that matches. Doing that by hand is a per-filter chore that takes 15 to 30 minutes. The script does it in one click and stays correct on re-runs.

The interesting parts of the script are not the geometry placement but the three things that go wrong silently: the Revit 2025 API changed `DetailLine` from a concrete class to abstract, the Legend view family type may not exist in a fresh project, and the V/G filter overrides can live on the view template rather than the view itself.

### Inputs

| Input | Required | Purpose |
|---|---|---|
| `IN[0]` Source view | Yes | Any view with V/G override filters (Floor Plan, RCP, Section, Elevation, 3D, Drafting). Use a "Select Model Element" node. |
| `IN[1]` Legend view | No | An existing empty Legend view to populate. If empty, the script auto-creates one named `Legend - <Source View Name>`. |
| `IN[2]` Title text type | No | A TextNoteType for the title. Accepts the type element, an ElementId, or a type name string. Falls back to a 1/2-inch auto-created type. |
| `IN[3]` Label text type | No | A TextNoteType for the filter labels. Same accepted formats. Falls back to a 1/4-inch auto-created type. |

The output is a dict: `{"legend_view": View, "regions": [...], "notes": [...], "warnings": [...]}`. Warnings are non-fatal - if the Legend family type does not exist, the script creates a Drafting view instead and tells you about it.


### The Three Traps

The script looks like a geometry exercise but the actual work is avoiding three traps that show up the first time you run it.

### Filters can live on the view template, not the view

V/G override filters are stored on the view they apply to, but the studio standard workflow is to bind a view template to a plan and put all the filters on the template. A plan view with no filter overrides of its own inherits the template's filters. Reading `source_view.GetFilters()` directly returns nothing in that case.

`get_effective_filter_view` returns the view template if one is bound, falling back to the view itself. The rest of the script reads filters from the effective source.

### The Revit 2025 API changed `DetailLine`

In Revit 2024 and earlier, `FilteredElementCollector(doc, view.Id).OfClass(DetailLine)` worked. In Revit 2025, `DetailLine` was made abstract in the native object model, and the call throws. The error message recommends using `OfClass(CurveElement)` then filtering by `isinstance(e, DetailLine)` in Python.

That is what `clear_previous_content` does. The script catches any `Exception` from the isinstance check and continues, so any other abstract detail types that may show up in future Revit versions do not break the cleanup.

### The Legend view family type may not exist

A fresh project loaded from a template often has no `ViewFamilyType` for `ViewFamily.Legend` - the type only gets registered the first time someone opens a Legend view in the UI. The script's `find_legend_view_family_type_id` will raise, and `create_legend_view` falls back to creating a Drafting view and trying to convert it via `Element.ChangeTypeId`. The conversion can fail in Dynamo because of how IronPython handles the `Element` static method. The script tries both the direct call and a CLR reflection call, and if both fail, emits a warning telling you to open a Legend view once in the UI to register the family type.

### Design Choices

The labels are placed with the text-note `XYZ` at `swatch_center_y + label_text_size_ft / 2.0`. That nudges the text baseline down by half the text height so the text appears vertically centred against the swatch. Without the nudge, the text would sit on top of the swatch because `TextNote.Create` positions the text by its insertion point at the baseline.

The underline is sized to the widest content row, not the source view width. A long filter name can push the underline beyond the swatch column, and a fixed-width underline either truncates the visible area or floats in empty space. The width calculation uses `max(row_widths + [title_width])` and draws the line from `(0, underline_y)` to that width.

The FilledRegion type is duplicated per filter and named `Legend - <FilterName>`. That gives the swatches stable, traceable types in the Project Browser and lets you find them later for manual editing.

# revit-dynamo-automation

Dynamo graphs for Revit that take the repetitive parts out of documentation and model set-up. Each folder holds the
graphs for one automation, an example input where one is needed, and a README with what it does, the time it saves,
its inputs and how it works.

| Automation                                          | What it does                                                                                                                                                                                                                        |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Revit sheet pipeline](revit-sheet-pipeline/)       | Three graphs that set up a project's sheets from one Excel sheet list: they create the sheets on the right title block, create a floor plan for each PLAN sheet with its level and view template, and place each plan on its sheet. |
| [View filters to legend](view-filters-to-legend/)   | Builds a legend from a view's filters: one colour swatch and one label for each visible filter, matched to the filter's surface or cut pattern colour, in a new Legend view at the same scale.                                      |
| [Worksets from Excel](worksets-from-excel/)         | Creates a workshared project's user worksets from a list of names in Excel.                                                                                                                                                         |
| [Center room tags](center-room-tags/)               | Moves every room's location point and its tag to the room's true centre, in the active view or in every plan view, verifying each point is inside the room.                                                                         |
| [Join structural columns](join-structural-columns/) | Attaches every structural column to the structural floor at its base and at its top (Cut Column, Maximum justification), choosing the right slab on levels with more than one.                                                      |
| [Join structural floors](join-structural-floors/)   | Joins every touching pair of structural floors in one named transaction, skipping pairs already joined, with the higher floor cutting the lower.                                                                                    |
| [Levels from Excel](levels-from-excel/)             | Creates, moves and renames a project's levels from one Excel list of names and elevations or floor-to-floor heights. Never deletes a level: levels not in the list are reported.                                                    |
| [Number along a path](number-along-path/)           | Numbers rooms, car spaces or any category in the order they fall along a line you draw (prefix, digits, step, suffix), and can tag each one in the plan you are in.                                                                 |
| [Orphaned tag cleaner](orphaned-tag-cleaner/)       | Finds tags left behind when their element in a linked model is deleted, lists them by view, and deletes them only when asked, never while a link is unloaded.                                                                       |
| [Align plans across sheets](align-plans-on-sheets/) | Moves the plan on each sheet so the model sits at exactly the same point of every sheet as on a reference sheet, whatever each plan's crop region.                                                                                  |
| [Door FRL check](door-frl-check/)                   | Finds doors in fire-rated walls whose own FRL is missing or below what the wall needs, selects them in Revit and saves a report. Changes nothing in the model.                                                                      |

## Requirements

- Revit 2025 or later, with its Dynamo (3.3 or later). The Python nodes use CPython 3, Dynamo's default.
- No packages: every graph uses Dynamo's own nodes and Python's standard library. Excel files are read directly, so Excel does not need to be installed.

## Using them

Open a graph in Dynamo Player (Manage → Dynamo Player) and fill in its inputs, or open it in Dynamo to see how it
works. Inputs that pick something from the model (a category, a tag type, a level, a sheet) are dropdowns in Dynamo
Player, listing what the open project has. Each graph runs in a single transaction, so one Undo reverses a run. Try a graph on a copy of the model before
using it on a live project.

## About

Built by Angus O at [aoarchi](https://aoarchi.studio). Write-ups of each automation: [aoarchi.studio/automations](https://aoarchi.studio/automations/).
Released under the MIT licence (see `LICENSE`).

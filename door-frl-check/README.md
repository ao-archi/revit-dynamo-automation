# Door FRL check

Finds doors in fire-rated walls whose own fire resistance level (FRL) is missing or lower than the wall needs: an apartment entry door off a rated corridor with no FRL, or a `-/60/-` door where the rules ask for `-/60/30`. It lists them with their wall and the rule they fail, selects them in Revit and saves a report. It changes nothing in the model.

**Time saved:** cross-checking the door schedule against the wall types door by door before a fire engineering review or a construction certificate issue is replaced by one run, with the doors to fix already selected.

## Files

- `Door_FRL_Check.dyn`
- `door-frl-rules.xlsx`: example rules, wall FRL to the door FRL it needs. Edit them to suit the project's fire engineering report

## The rules workbook

Sheet `Rules` (or the first sheet), a header row, then one rule per row:

| Column | What it is |
| --- | --- |
| A Wall FRL | A wall rating, such as `-/60/60` or `120/120/120` |
| B Door FRL needed | What a door in that wall needs, such as `-/60/30` |
| C Note | Optional: where the rule comes from |

A wall FRL with no row needs a door with any FRL, and the result lists it so a row can be added.

## Run it

1. Manage → Dynamo Player, open `Door_FRL_Check.dyn`.
2. Choose every door in the model, or open a plan and choose the doors in the active view.
3. Run. Read the result: the doors to fix are selected, so Temporary Hide/Isolate shows them at once.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Doors to check | Every door in the model | A dropdown: every door in the model, or the doors in the active view |
| Required door FRL | From the rules workbook | A dropdown: each wall FRL needs the door FRL on its row, or any FRL at all |
| Rules workbook | `door-frl-rules.xlsx` | The .xlsx file, used with From the rules workbook |
| FRL parameter | blank | Blank: `Fire_Rating_FRL` (the BEP's shared parameter), then Revit's own Fire Rating. Or the name of another text parameter holding FRLs |
| Select the doors to fix | `true` | On: selects the doors that fail in Revit |
| Save the report to | Desktop | A dropdown: Desktop, Documents, the model's folder, or no report |

## How it works

- FRLs are read as structural adequacy, integrity and insulation in minutes: `-/60/30`, `60/60/60`, `120/120/120`, with `-` for none. `60-60-60`, `FRL 90/90/90` and other dashes read the same; `-/-/-` and `FRL_NoRating` count as no rating.
- Each FRL comes from the door or wall itself first, then its type, so a rating set on one door overrides its type.
- A door passes when every part of its FRL is at least the part required: a `-/120/30` door passes a `-/60/30` rule.
- Doors are judged by their host wall. Walls without an FRL are not checked, and demolished doors and doors not hosted by a wall are left out; the result counts each.
- The report workbook lists every door in a rated wall with its result, mark, level, rooms, both FRLs, where they were read from and the rule used, the doors to fix first.

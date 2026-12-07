# Join structural columns

Attaches every structural column to the structural floor at its base and at its top (Cut Column, Maximum justification), choosing the right slab on levels with more than one.

**Time saved:** Attaching a column by hand means Attach Top/Base twice, picking the slab each time; on a model with hundreds of columns that is hundreds of picks. The graph does them all in one run and reports any it could not attach, with the reason.

Write-up on the website: [https://aoarchi.studio/automations/join-structural-columns/](https://aoarchi.studio/automations/join-structural-columns/)

## Files

- `Join_Structural_Columns.dyn`

## Run it

1. Make sure the floors the columns sit on and reach have Structural ticked.
2. Run the graph. It has no inputs.

Every graph opens in Dynamo Player with the inputs below. Try it on a copy of the model first.

## Inputs

None: it works on the open model.

## Changes in this version

- ElementId reads go through _id_int (9 lines): ElementId.Value first, IntegerValue only as a fallback.

## How it chooses the slab

For each end of a column, the graph gathers the structural floors on the level that end is hosted on, then works out each floor's height range, whether the column's axis passes through it, and how far it is from the column in plan. It ranks them:

- **Base:** the floor with the lowest top first, as the slab the column sits on.
- **Top:** the floor with the highest bottom first, as the slab the column reaches.
- **Ties:** a floor the column's axis passes through wins, then the nearest in plan, then the lowest element id, so every run picks the same way.

It then takes the first floor in that list that is not already attached to the column's other end, so on levels with more than one slab (rebates, setdowns, thickenings) the base and the top each find their own.

## What it skips and reports

Columns that are demolished, in a group, pinned, or not a family instance are skipped and counted. An end that is already attached keeps its slab: if its justification and cut style already match it is left alone, and if not they are corrected. A column whose base and top are hosted on the same level cannot be attached to one slab at both ends, so the report says to set its Top Level to the level above and run it again.

The whole run is one transaction. The report in the Watch node lists:

| Result | Meaning |
| --- | --- |
| Successes | Both ends attached |
| Partials | One end attached; the other was skipped or failed |
| Fails | Neither end attached, with the reason |
| Errors | An end the graph could not read or attach, such as a column with no hosted level or a level with no structural floor |

It also counts the columns, structural floors and levels found, and how each slab was chosen: by the column's axis passing through it, or by height alone.

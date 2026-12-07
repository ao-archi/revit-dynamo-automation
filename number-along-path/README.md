# Number along a path

Numbers the elements of one category in the order they fall along a line you draw: car spaces down an aisle, storage cages, rooms along a corridor, apartments around a core. Prefix, start number, digits, step and suffix are all inputs, and the numbers run zigzag along the path or one side first. It can also tag each numbered element in the plan you are in.

**Time saved:** renumbering and retagging a basement's car spaces or storage cages one at a time after every layout change is replaced by drawing one line and running the graph.

## Files

- `Number_Along_Path.dyn`

## Run it

1. Open the plan of the level to number. Draw the path with model or detail lines (one line, a spline, or several lines joined end to end) through the elements in the order you want.
2. Select the path line(s).
3. Manage → Dynamo Player, open `Number_Along_Path.dyn`. Pick the category from the dropdown, set the numbering, and, to tag them too, switch **Tag them in this view** on and pick the tag type.
4. Switch **Preview only** on and run. Read the result.
5. Switch Preview off and run. One Undo reverses the whole run, numbers and tags. Delete the path lines when you are done.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Category | Parking | A dropdown of Revit's categories: Parking, Rooms, Areas, Generic Models, Specialty Equipment... |
| Parameter | blank | Blank: Number for rooms and areas, Mark for everything else. Or the name of a text parameter |
| Prefix | `B1-` | Text before the number |
| Start number | `1` | The first number |
| Digits | `3` | Pad with zeros to this many digits (`001`). `0`: no padding |
| Step | `1` | Added for each next element: `2` for odd or even numbers |
| Suffix | blank | Text after the number |
| Search distance (mm) | `4000` | Elements whose point is within this distance of the path are numbered |
| One side first | `false` | On: the left side of the path first, then the right. Off: zigzag in path order |
| Reverse direction | `false` | On: start from the other end |
| Active view's level only | `true` | On: only elements on the level of the plan view you are in |
| Tag them in this view | `false` | On: each numbered element shown in the view you are in, with no tag there yet, gets one |
| Tag type | none | A dropdown of the project's family types: pick the tag, such as a Parking Tags type for parking, Room Tags for rooms, or a multi-category tag |
| Preview only | `false` | On: report the numbers and tags it would give and change nothing |

## How it works

- The path runs from the free end of the line drawn first. Lines drawn in pieces, in any direction, are joined end to end (within 20 mm); a gap stops the run with its location.
- Each element's point (its insertion point, the middle of a line-based element, or the middle of its bounding box) is placed along the path. Elements further from the path than the search distance are left alone.
- Left and right are as seen walking along the path. Zigzag order treats elements directly opposite each other (within 10 mm along the path) as a pair, left first.
- Numbers already right are left untouched, so a second run changes nothing. Numbers that would repeat one already used off the path are listed as clashes.
- Tags go at each element's point, horizontal and without a leader, ready to adjust by hand. Rooms get room tags and areas area tags (in an area plan); other categories take their own tag category or a multi-category tag. An element that already has a tag in the view is not tagged again. The tag type is checked against the category before anything changes.
- Grouped elements, and in a workshared model elements borrowed by someone else, are skipped and listed. If the view itself is borrowed, the numbers still change and no tags are placed.

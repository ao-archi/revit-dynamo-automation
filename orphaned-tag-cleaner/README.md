# Orphaned tag cleaner

Finds tags whose element in a linked model no longer exists, which Revit marks as orphaned: door, window and other element tags, and room, area and space tags. It lists them by view, and deletes them only when you switch Delete on.

**Time saved:** hunting through every plan for tags left behind when a linked apartment model changes is replaced by one run before each issue.

## Files

- `Orphaned_Tag_Cleaner.dyn`

## Run it

1. Load every Revit link (Manage → Manage Links).
2. Manage → Dynamo Player, open `Orphaned_Tag_Cleaner.dyn` and run with **Delete orphaned tags** off. Read the list, by view.
3. Switch Delete on and run again. One Undo brings the tags back.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Delete orphaned tags | `false` | Off: list them only. On: delete them |
| Save the report to | Desktop | A dropdown: Desktop, Documents, or the model's folder (the Desktop for a cloud model) |

## How it works

- Orphaned tags only happen with links: deleting an element in the host model deletes its tags, but deleting one in a linked model leaves its tags behind.
- Tags of an unloaded link look orphaned while the link is unloaded, so nothing is deleted while any link is unloaded: the run stops and names the unloaded links.
- Tags in detail groups, and in a workshared model tags in views someone else has borrowed, are skipped and listed.
- The report workbook lists every orphaned tag with its view, category, tag type, element id and whether it was deleted.

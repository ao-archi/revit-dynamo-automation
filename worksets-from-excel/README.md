# Worksets from Excel

Creates a workshared project's user worksets from a list of names in Excel. Names that already exist are skipped, and existing worksets are never renamed or deleted.

**Time saved:** Typing a standard set of worksets into the Worksets dialog for every new project is replaced by one run from the office list, so every project starts with the same names.

Write-up on the website: [https://aoarchi.studio/automations/worksets-from-excel/](https://aoarchi.studio/automations/worksets-from-excel/)

## Files

- `Worksets_From_Excel.dyn`
- `worksets-example.xlsx`

## Run it

1. Enable worksharing on the project.
2. List the worksets in column A of an .xlsx file (see `worksets-example.xlsx`).
3. Run the graph and pick the file.

Every graph opens in Dynamo Player with the inputs below. Try it on a copy of the model first.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| Excel workset list | `.\worksets-example.xlsx` | An .xlsx file: one workset name per row in column A. |

## Changes in this version

- ElementId reads go through _id_int (1 lines): ElementId.Value first, IntegerValue only as a fallback.

## How it works

### Introduction

A Dynamo graph that reads a list of workset names from an Excel file and creates them in the active Revit document. The graph is a single Python block plus a file-path input and a watch node, intended to run from DynamoPlayer in a workshared project.

The script reads column A of the first sheet, validates each name against Revit's workset name rules, deduplicates, skips any that already exist as user worksets, and creates the rest. Re-runs are safe and idempotent: the script never deletes user worksets because doing so would orphan every element owned by them, which Revit cannot undo.

The interesting parts of the script are not the workset creation itself (one call) but the validation and safety rails. The Excel parsing is the same zero-dependency ZIP-of-XML technique the sheet pipeline uses. The workset name validator handles the full set of characters Revit rejects, the case-insensitive duplicate check works around the fact that Revit treats `FOO` and `foo` as the same workset, and the `overwrite` flag is intentionally a no-op to prevent accidental data loss.

### Inputs

| Input | Required | Purpose |
|---|---|---|
| `IN[0]` Excel file path | Yes | Path to a `.xlsx` file. One workset name per row, column A of the first sheet. |
| `IN[1]` overwrite flag | No | Reserved boolean, default `False`. The script never destroys existing user worksets regardless of this flag, but the warning text changes to make the intent obvious. |

The output is a dict: `{"created": [...], "skipped": [...], "errors": [...], "warnings": [...]}`. Watch for the summary line in `warnings` (last entry) for a count of created, skipped, and errors.

The script requires the document to be workshared. If it isn't, the script raises an early error before doing any work, so the user gets a clear message instead of a stack trace.


### Excel File Layout

The script expects a single column of workset names in column A. No header row, no other columns. A typical input file:

```
ARCH_INT
ARCH_EXT
STRUCT
MECH
ELEC
PLUMB
```

The parser also handles two common edge cases that break the obvious one-line-per-row assumption: rich-text cells (where the string lives across multiple `<t>` children) and inline-string cells (where the value is in `<is><t>` rather than the shared-strings table). Both formats come out the same way as a normal text cell.

The 64-character limit is enforced at the validator, not the parser, so an over-long name gets reported as an error row with a clear message rather than a stack trace from `Workset.Create`.

### The Safety Rails

Three things the script refuses to do:

**No deletion of user worksets.** The `overwrite` flag is intentionally a no-op. Deleting a user workset that owns elements orphans them in the Revit model: the elements keep existing but lose their workset assignment, and the only way to recover is manual reassignment or rolling back the file. The script raises the flag, processes the rest of the file, and tells the user the flag did nothing.

**Case-insensitive duplicate detection.** Revit treats workset names as case-insensitive. The script reads `_get_existing_user_workset_names()` into a lowercase-keyed dict and compares against lowercase input, so `ARCH` and `arch` in the same Excel file are flagged as duplicates, and `ARCH` in the file vs `arch` already in the project is flagged as a skip.

**Strict name validation.** The set of characters Revit rejects is not documented in one place, but the script's `_is_valid_workset_name` covers the full set: `\ / : ; * ? < > | " \` { } [ ]` plus empty names and names over 63 characters. The error message lists the rejected characters so the user can fix the source data without trial and error.

### Why It Won't Re-Run Clean

A user workset created by the script can be opened, renamed, or have elements added to it between runs. On the next run, the script sees it as existing, marks it as `skipped`, and moves on. The script's only state-of-the-world check is "does a user workset with this name exist?" - it does not try to verify that the existing workset matches what the Excel file would have created, because the only meaningful check (is this a Revit user workset?) is the same one it already does.

---
name: pricing-engine-sheets
description: "Build, import, edit and price lender sizers in the Pricing Engine Sheets workspace through MCP: folders, spreadsheets, tabs, tables, cell values and formulas, formats and input widgets, form tables, and running a computation with inputs in and outputs back. Use when the user mentions Sheets, a sizer or rate sheet workbook, importing an Excel file, rebuilding a lender program (like Constructive Surge) as a sheet, or pricing against a spreadsheet."
---

# The Sheets workspace

Sheets is Pricing Engine's spreadsheet app. Its tools exist only for users with Sheets access; when they are missing, an admin has not granted it. Every tool acts as the user with their sharing role: a viewer can read and run computations, an editor or owner can change things. Something you can't see answers `NOT_FOUND`.

## How a spreadsheet is built

- **Folders** hold spreadsheets and can nest. `listSheetFolders` shows each folder's `path`, your `role` and `can_edit`, and the spreadsheets inside.
- **Tabs** (pages) are the tab bar of a spreadsheet.
- **Tables** sit on a tab, laid out in rows left to right (`layout: { row, col }`). Each table is its own grid starting at A1; there are no free-floating cells.
- **Formulas reference other tables by name**, quoted: `='Rate Sheet'!B5`, `=VLOOKUP(B2,'Margins'!A2:C40,3,0)`. Table names are unique across the spreadsheet. Renaming a table with `updateSheetTable` rewrites every formula that names it; renaming a tab changes nothing in formulas.
- **Form tables** (`form: true`) hold the inputs. A cell becomes an input when it carries an `input` widget (`formatSheetCells`). Only input cells in form tables can be set by `runSheetCompute`, and `getSheet` lists them as `input_cells`. Output cells are any cells you read back.
- **Formats** are per cell (bold, colors, alignment, borders, display type) plus per-column display types. Headers and labels are plain cell values.
- **Named ranges are not stored.** The editor's defined names last only for the editing session; write the range into the formula instead. Imported workbooks have their defined names written into the formulas for you.

## Bringing in a lender workbook

1. Pick or create the destination: `listSheetFolders`, then `createSheetFolder` (with `parent_id` for a folder inside a folder; it reuses a folder that already exists).
2. `importSheetWorkbook` with `content_base64` + `file_name`, or `source_url`. Every worksheet, hidden ones included, becomes a tab with one table named after it, so cross-sheet formulas keep working. Up to 4 MB; .xlsx, .csv or a .zip of CSVs.
3. `getSheet` to see the tabs and tables, then `readSheetCells` on the main tab to check formulas compute: look at `computed` for `#REF!`, `#N/A` or `#VALUE!`. An error that the original workbook also shows is not an import problem.

## Rebuilding a program natively (the Constructive Surge layout)

Surge is organised as tabs of purpose-built tables: an inputs/outputs tab (the form), program tabs holding leverage, margin, rate, adjustment, seasoning and max-LTV tables, a validations tab, and a qualifying-rent tab. To build one like it:

1. `createSheet` in the folder with the tabs and tables you need (or `duplicateSheet` an existing program and edit it).
2. Add or arrange tables with `addSheetTable` / `updateSheetTable` (`layout`, `rows`, `cols`, `column_widths`). Name tables for what they hold; formulas will use those names.
3. Fill lookup tables and labels with `writeSheetCells`, a block per call: `writes: [{ range: "A1", values: [["LTV", "Rate"], [0.65, 0.0725]] }]`. Strings starting with = are formulas.
4. Make the inputs: set `form: true` on the inputs table, write the default values, then `formatSheetCells` with `widget: { type: "input" }` on those cells (or `dropdown` with `options` for a pick list). Set display types (`currency`, `percent`) on cells or `columns`.
5. Write the calculation formulas, then `readSheetCells` to see every result, and fix what errors.
6. Test it like pricing does: `runSheetCompute` with `inputs` for the form table and `outputs` for the result ranges. Nothing is saved.

## Changing structure safely

- `addSheetTab` comes with one table; rename it with `updateSheetTable` or pass `table_name`. `updateSheetTab` renames or reorders tabs.
- `updateSheet` renames a spreadsheet or moves it to another folder; `updateSheetFolder` renames a folder or moves it (`parent_id`, or `move_to_root`).
- `deleteSheetTab` and `deleteSheetTable` are permanent (no trash) and need `confirm: true`. The unconfirmed call previews what goes and which formulas elsewhere would turn into `#REF!`; show that to the user and ask.
- Writes land in the saved spreadsheet straight away. If someone has it open in the editor they see the change after a reload.

## Ids you will see

| Id | Comes from |
|----|------------|
| folder `id` | `listSheetFolders`, `createSheetFolder` |
| `spreadsheet_id` | `listSheetFolders`, `createSheet`, `importSheetWorkbook`, `duplicateSheet` |
| tab `page_id`, `table_id` | `getSheet` (also returned by every structure change) |

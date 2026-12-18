# json-lens

A JSON viewer for people who don't read JSON. It shows any JSON file as a tree-table: folders you can expand, columns for each field, and spreadsheet-style highlight rules.

It started from an asset size analyzer in Unity that exports its results to JSON. json-lens is a way to hand that export to someone outside Unity.

## Use it

Open `index.html` in a browser. Drop a `.json` file on the page, or click **Open JSON**. Click **Load sample** to see an asset size report.

No build step and no dependencies. It's one HTML file.

## What it does

- **Tree-table.** Objects and arrays become folders. Plain values become columns. If an object has a `name`, `label`, `title` or `id`, that's used as its row label. A single array of child objects (like `children`) shows as the folder's direct children.
- **Folder totals.** Folders with no value of their own show the sum of their children for number columns, in italics.
- **Highlight rules.** Pick a column, a condition (`>`, `>=`, `<`, `<=`, `=`, `!=`, `contains`, `is empty`), a value and a color. Values like `10MB` or `512KB` work for size columns. Rules run top to bottom and the first match colors the cell.
- **Warnings that bubble up.** Rules with **Warn** checked add a count badge to the row and to every parent folder, so you can follow the trail down to the problem.
- **Sorting.** Click a column header to sort each folder's children by that column. Click again to reverse, and a third time to go back to file order. Sorting only changes the view, never the file. Empty values always sort last.
- **Search.** Filters to matching rows and keeps their parent folders visible.

Rules are saved in the browser. **Export rules** downloads them as `rules.lens.json`.

## Size columns

Columns whose name contains `size` or `bytes` are treated as bytes and shown as KB, MB and GB.

## Samples

`samples/asset_sizes_sample.json` is made-up data shaped like an asset size export.

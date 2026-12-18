# Tunebook

A JSON viewer and editor for game data, made for people who don't read JSON. It shows any JSON file as a tree-table: folders you can expand, columns for each field, and spreadsheet-style highlight rules.

It's meant for game data and tool exports: hand a JSON file to someone who doesn't open code editors and they can still read it, sort it and spot problems.

## Use it

Live at **https://tunebook.pages.dev** (Cloudflare Pages, redeployed on every push to `main`). Or open `index.html` in a browser.

Tunebook opens on the raw JSON side with sample game data already in the paste box: characters (including bosses), worlds with levels, item types and items. Press **Table** (or Ctrl+Enter) to explore it as tables, or paste your own JSON; pasting while the sample is showing replaces it all. You can also drop a `.json` file anywhere on the page or use **Open JSON** in the top bar. **New** in the top bar goes back to an empty paste box; pressing Table with nothing pasted returns to the open file.

No build step and no dependencies. It's one HTML file.

## What it does

- **Light and dark.** The sun/moon button in the top bar switches themes. It starts from your system setting and remembers your choice.

- **JSON / Table switch.** The switch at the top flips between the raw JSON and the table. Both views open at the same spot in the file. The raw view keeps rule colors and underlines edited values.

- **Tree-table.** Objects and arrays become folders. Plain values become columns. If an object has a `name`, `label`, `title` or `id`, that's used as its row label. A plain value in a list is a row named by the value, and editing the name edits the value. A single array of child objects (like `children`) shows as the folder's direct children.
- **Sections.** Each top-level part of the file (characters, worlds, items) gets its own table with its own columns. The section title and column headers stay pinned while you scroll through that section. Plain values at the top of the file (game name, version) show above the tables.
- **Readable headers.** Field names like `goldReward` show as "Gold reward".
- **Gradient rules.** Pick `gradient` as a rule's condition to shade cells from a min to a max value, with a color at each end (or none at the low end for a simple heat map). Leave min or max blank to use the list's lowest or highest. Values past the ends use the end color. Other rules can still color the text. The templates include a heat map and a red to green gradient.
- **Pins.** Hover a folder row and click the pin next to its drag handle to show its rows as their own section at the top, with their own header, totals and charts. Pinned rows use the rules of the section they came from, and edits there are the same edits. A pinned row shows a pin ↑ badge by its name that jumps to its pinned section. The pin itself is a toggle: click it again, on the row or on the pinned section's title, to put the rows back. Pins are saved by row name in the rules file under `pins`.
- **Nested values.** Inside a row, a list of plain values (like `weakTo: ["Fire", "Ice"]`) shows as one cell, "Fire, Ice", and edits as comma-separated text. A small object of plain values (like `position: {x, y}` or `stats`) shows as columns such as Position › X. A list of numbers (like an XP curve) shows as numbered rows with the numbers in a column you can total, chart and rule. Fields that sit on a section itself (like a map's width and height) show under the section title.
- **Data mistakes.** A number saved as text ("125") in a number column is underlined, gets a warning icon and is counted as a warning; editing the cell turns it back into a number. A null shows as *null* so it isn't mistaken for a missing field. Column types are worked out per section from the most common type in each column.
- **Lists that point at another section.** A list column can be a reference column too, like a spawn's `enemies` pointing at Characters. Each name is checked and linked on its own, and names that aren't rows there are marked red. Editing opens one dropdown per name, in order and with repeats, with a remove button on each and an Add dropdown.
- **Asset paths.** A value like `Assets/Prefabs/Characters/Aria.prefab` shows as its file name with a file icon. The Unity version pings the asset when you click it.
- **Colors.** Hex colors like `#FFD43B` show with a color block. Double-click one to change it with the color picker; typing still edits the hex. An alpha part (`#FFD43B80`) is kept as it is.
- **Dropping files.** Drop a JSON file anywhere to open it. Drop a `.tunebook.json` rules file to apply its rules, or drop both together to open a file with its rules.
- **Flat files read like a spreadsheet.** Rows without a name field are numbered 1, 2, 3. A list wrapped in another list (`[[...]]`) opens as the inner list. A plain object of settings is a Key / Value table. A list of lists (like rows from a CSV) gets columns A, B, C. Tables with no folders drop the folder and file icons, and words in a number column align left.
- **Moving columns.** Drag a column header left or right to move the column. This only changes the view; the file keeps its key order. The order is saved with your rules (under `columns` in the rules file), and **Reset columns** on the section title puts them back.
- **Row names.** Rows are named by their `name`, `label`, `title` or `id` field. To name them by something else, open a column's rules and tick **Use as row names**: that value shows in the Name column for every row in the section, the old name field becomes a normal column, and editing a name writes to the chosen field. The Name column stays pinned on the left when you scroll sideways. A **by …  ✕** note on the Name header switches back. Saved in the rules file under `names`.
- **Totals.** Every section ends with a Total row that stays pinned to the bottom of the screen while the section is in view, like the column headers at the top. Under each number column, a dropdown lists the column's sum, average, max and min; pick one to show it there. Folder rows show the same total for the rows inside them. Totals are never saved into the data; the choice is saved in the rules file under `folders`.
- **Charts.** The bar button next to a column's total charts that column under the section, in the table's current order. Each chart can be Bars, Columns, Line, Scatter or Share (each row's part of the total, top five plus Other). Compare adds a second column: side by side for bars, columns and lines, or as the other axis in a scatter. When the two columns differ a lot in size, each is shown as a percent of its own max so both stay readable. In sections with folders, a row filter picks what to chart: top rows, every row inside, or a specific row. Picking a row that has rows inside opens another dropdown for the next level, like Elf › Inventory. The filter is saved by row name, so dragging rows keeps it. Click any bar, point or slice to jump to its row. Charts are saved in the rules file under `charts`.
- **Highlight rules, per column and per section.** Click ◧ on a column header to set that column's rules in that section: a condition (`>`, `>=`, `<`, `<=`, `=`, `!=`, `contains`, `is empty`, `is highest`, `is lowest`), a value and a color. `is highest` and `is lowest` compare a row with the other rows in its own list, so in Worlds they pick the best level in each world, and the best world when folder rows show a sum. Values like `10MB` work for size columns. The ◧ on a section title sets rules for every column in that section, and **Rules for every section** in the side panel covers the whole file. A column's own rules are checked first, then the section's, then the file's, and the first match colors the cell. A section-wide "is empty" rule only checks fields the row's neighbours have, so a level isn't flagged for missing a world's fields.
- **Templates.** Each rules popover has a template list that only shows templates that fit the column: warn when empty, highest and lowest in each list, outliers (2 standard deviations, worked out from the column's values), top and bottom 25%, file size bands, rarity colors, a color for each value, gray out false. Picking one replaces that column's rules.
- **One rules file.** Every rule, at every level, lives in one list. **Save rules** in the side panel saves it as `<data name>.tunebook.json` (each rule names its `section` and `col`), and **Load rules** replaces the current rules with a saved file. A rule in the file without a `section` applies to every section that has its column.
- **Warnings that bubble up.** Rules with **Warn** checked add a count badge to the row and to every parent folder, so you can follow the trail down to the problem.
- **Sorting.** Click a column header to sort that section, like a spreadsheet. Click again to reverse, and a third time to go back to file order. Sorting never changes the file: a banner on the section says what it's sorted by and has a **Back to file order** button, and each row shows its position in the file (#3) while sorted. Columns keep their widths when you sort. Empty values always sort last.
- **Editing like a spreadsheet.** Click a cell and start typing, press Enter, or double-click. Arrow keys move, Tab and Enter save and move on, Esc cancels, Delete clears a value (removes the field). Yes/no cells flip on double-click. Numbers stay numbers: typing text into a number column is refused. Folder cells that show totals can't be edited, since the values belong to the rows inside.
- **Links between rows.** A text value that matches the name (or `id`) of a row in another section becomes a link with a ↗ button. In the sample, each world's boss links to that boss in Characters. The row being pointed at shows ↩ and a count, and its tooltip lists where it's used.
- **Reference columns.** In a column's popover, **Values come from** can point the column at another section, so its values must be the name (or `id`) of a row there. Editing a cell then gives a dropdown of that section's rows, and a value that isn't one is underlined in red and counted as a warning. A plain list of strings works as a section too; in the sample, Item types is just `["Weapon", "Armor", "Consumable", "Trinket"]`, Items → Type comes from it, and Worlds → Boss comes from Characters; Lucky Coin's type is misspelled on purpose. The setting is saved in the rules file under `references`.
- **Renaming fields.** Double-click a column header to rename that field in every row of the section. Key order in the file is kept, highlight rules follow the new name, and Undo renames it back.
- **Moving rows.** Drag the ⠿ handle at the left end of a row. The row follows the pointer and the list opens a gap where it will land; an open folder moves with everything inside it. A row can move anywhere in its own list, or into another list where most of its fields already appear, so a level can move to another world but an item can't go into Characters. While dragging, places it can go light up and the rest dims. Hover the top or bottom half of a row to go before or after it, on a folder to add it at the end of that folder, or on a section title to add it at the end of the section. In a sorted section, drops go to the end of the list. Alt+Up/Down moves the selected row within its list. Moves count as changes and can be undone.
- **Change tracking.** Edited cells get an orange corner, and the top bar shows how many changes aren't saved yet. **Undo** or Ctrl+Z steps back one edit. **Download JSON** saves the edited file with 2-space indents, and **Copy JSON** copies it. New fields are added at the end of their object.
- **Search.** Filters to matching rows and keeps their parent folders visible.

Rules are also kept in the browser between visits.

## Size columns

Columns whose name contains `size` or `bytes` are treated as bytes and shown as KB, MB and GB.

## Samples

`samples/game_data_sample.json` is made-up game data. The same data is inlined in `index.html` so **Load sample** works when the page is opened from disk.

## Privacy

Tunebook makes no network requests. Files you open or paste are read in your browser and never uploaded. The browser keeps only your settings (rules, totals, references, charts, pins and theme), never the JSON itself. **Forget saved settings**, at the bottom of the Rules panel, removes all of it.

## Site

Besides the app at `/`, the repo serves three short guide pages (`/json-to-table/`, `/game-data-json-editor/`, `/json-conditional-formatting/`), plus `sitemap.xml`, `robots.txt` and `og.png` for link previews. Links ending in `/?sample` open the app with the sample data loaded.

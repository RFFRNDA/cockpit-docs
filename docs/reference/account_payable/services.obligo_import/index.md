# account_payable.services.obligo_import

A pasted Obligo sheet: read line by line, then saved whole or not at all.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.obligo_import`

## Remarks

The newest list of a facility stands (`ObligoList.standing_on`), so a list saved without the lines that could not be
read would hide them from whoever reads the facility; one unreadable line therefore saves nothing.

## Classes

| Class | Description |
| :--- | :--- |
| [Carried](classes/Carried/index.md) | The cells of a line of the list that is replaced, which a new line of the same BTD takes where it leaves them empty. |
| [Line](classes/Line/index.md) | The cells of one line of a list as `read_row` reads them. |
| [Pasted](classes/Pasted/index.md) | What `parse` read: the lines, the problems with their sheet lines, and `{heading: filled cells not read}`. |

## Functions

| Function | Description |
| :--- | :--- |
| [carried_cells](functions/carried_cells.md) | `{BTD pk: Carried}` of the list that `as_of` replaces for `facility`, the cells its lines have filled in. A paste of BTDs alone is a new list, and the list that stands would otherwise lose what was typed on the old one. |
| [correct](functions/correct.md) | Write `row` (what `read_row` read) over `line`: '' once saved, else why not. An empty name takes the vendor off. |
| [parse](functions/parse.md) | The lines of a pasted sheet: `Pasted(rows, problems, unread)`; `rows` is`[(sheet line, Line)]` and `problems` is `[(sheet line, why not)]`. |
| [read_row](functions/read_row.md) | The cells of one line (a mapping of `name`, `btd`, `due_date`, `disbursed_on` and `amount`, any of them missing) as `(Line, '')`, else `(None, why not)`. Only the BTD must be there: the name, the dates and the Tagihan are what whoever pasted may not know. A cell with no BTD number in it is kept as typed, for the readers of the list to see that no payment carries it. |
| [save](functions/save.md) | The list of `facility` as of `as_of` with the lines `parse` read, or nothing: a line whose name no vendor can be made of goes into `result.errors` and rolls the whole list back, vendors made for the lines before it included. A line with no name has no vendor; a cell it leaves empty is taken from the line of the same BTD in the list this one replaces (`carried_cells`). |
| [vendor_named](functions/vendor_named.md) | The vendor `name` stands for, made when it names none; `known` keeps one look-up for each name of a sheet. |
| [vendor_of](functions/vendor_of.md) | `(vendor, why not)` for the name of a line: no name is no vendor and no problem, a name no vendor can be made of is the problem. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [HEADING](attributes/HEADING.md) | Pola regex batas kata untuk mengenali kata `btd` secara case-insensitive pada baris header tempelan Obligo. |
| [LABELS](attributes/LABELS.md) | Pemetaan kunci judul kolom sheet Obligo ke peran field internal, `unread`, atau `skip`. |
| [LONGEST](attributes/LONGEST.md) | Batas maksimum karakter input yang diambil dari panjang terpendek antara `Vendor.name` dan `Btd.number`. |
| [NO_VENDOR](attributes/NO_VENDOR.md) | Pesan error ketika teks nama penerima pada baris Obligo tidak dapat dibuatkan `Vendor`. |
| [POSITIONAL](attributes/POSITIONAL.md) | Tuple urutan tiga peran kolom default (`'name'`, `'btd'`, `'due_date'`) untuk teks tempelan tanpa baris header. |
| [SHEET_TITLES](attributes/SHEET_TITLES.md) | Frozenset judul sub-bagian sheet (`'belum jalan'`, `'pengajuan baru'`) yang dilewati sebagai baris non-data. |

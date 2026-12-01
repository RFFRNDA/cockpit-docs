# Functions (account_payable.services.obligo_import)

| Function | Description |
| :--- | :--- |
| [carried_cells](carried_cells.md) | `{BTD pk: Carried}` of the list that `as_of` replaces for `facility`, the cells its lines have filled in. A paste of BTDs alone is a new list, and the list that stands would otherwise lose what was typed on the old one. |
| [correct](correct.md) | Write `row` (what `read_row` read) over `line`: '' once saved, else why not. An empty name takes the vendor off. |
| [parse](parse.md) | The lines of a pasted sheet: `Pasted(rows, problems, unread)`; `rows` is`[(sheet line, Line)]` and `problems` is `[(sheet line, why not)]`. |
| [read_row](read_row.md) | The cells of one line (a mapping of `name`, `btd`, `due_date`, `disbursed_on` and `amount`, any of them missing) as `(Line, '')`, else `(None, why not)`. Only the BTD must be there: the name, the dates and the Tagihan are what whoever pasted may not know. A cell with no BTD number in it is kept as typed, for the readers of the list to see that no payment carries it. |
| [save](save.md) | The list of `facility` as of `as_of` with the lines `parse` read, or nothing: a line whose name no vendor can be made of goes into `result.errors` and rolls the whole list back, vendors made for the lines before it included. A line with no name has no vendor; a cell it leaves empty is taken from the line of the same BTD in the list this one replaces (`carried_cells`). |
| [vendor_named](vendor_named.md) | The vendor `name` stands for, made when it names none; `known` keeps one look-up for each name of a sheet. |
| [vendor_of](vendor_of.md) | `(vendor, why not)` for the name of a line: no name is no vendor and no problem, a name no vendor can be made of is the problem. |

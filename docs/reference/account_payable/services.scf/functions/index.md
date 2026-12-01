# Functions (account_payable.services.scf)

| Function | Description |
| :--- | :--- |
| [among](among.md) | The pks of the APs that are SCF, as a set: of `entry_ids` when named, of every AP when not. The filter by SCF reads it, so "not SCF" is every AP that is not in it, and with no Obligo list at all that is every AP. |
| [annotate](annotate.md) | Set `is_scf` on each of `entries`: what `marks` says of its pk, None for an AP it says nothing of. The AP list passes the APs of its page, the approval matrix those of the lines it draws, and its PDF all of them. |
| [marks](marks.md) | `{AP pk: True or False}` for the APs of `entry_ids` that have a BTD/VER number on a payment: True when one of those numbers is on a line of an Obligo list, False when none is. |
| [would_lose](would_lose.md) | `(by_line, by_list)`: two `Counter`s (a pk that costs no AP reads 0) of how many APs stop being marked SCF if that one line, or that one list with all its lines, is deleted. An AP loses the mark when every line that carries one of its BTDs is among the deleted ones. Reads the lines the way `marks` does, every line of every list. |

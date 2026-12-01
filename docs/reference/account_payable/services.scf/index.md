# account_payable.services.scf

Is an AP paid with supply chain finance: does a BTD/VER number on one of its payments stand on a line of an Obligo list?

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.scf`

## Remarks

Read when the AP list or the approval matrix draws (`annotate`), for the APs it draws, and stored nowhere: a list pasted
or a line deleted changes the answer at once, and `Btd` is already the one table the lists point at. A payment that is
dead counts as in `APEntry.btd_vers`.

This reads every line of every list, the replaced lists too, where `ObligoList.standing_on` (what Needs attention and the
Obligo page read) is the list that stands for each facility.

DEBT: which lists decide SCF is written, with no decision from Treasury behind it. Replaced lists count on the guess that a
payment settled since drops off the newer lists and was financed all the same. Treasury saying whether an older list still
decides SCF removes it.
DEBT: the split of the aging by SCF is not built. It needs this rule over every AP (about 20,000 in prod); `among` with no
APs named reads it for all of them, and the aging reading it removes this.
DEBT: every Obligo list is read as a list of SCF payments and its facility is ignored, so a payment financed under a
facility whose list was never pasted reads as not SCF. Treasury saying what the lists stand for removes it.

Also marked where it stands: who may see the mark (`annotate`).

## Functions

| Function | Description |
| :--- | :--- |
| [among](functions/among.md) | The pks of the APs that are SCF, as a set: of `entry_ids` when named, of every AP when not. The filter by SCF reads it, so "not SCF" is every AP that is not in it, and with no Obligo list at all that is every AP. |
| [annotate](functions/annotate.md) | Set `is_scf` on each of `entries`: what `marks` says of its pk, None for an AP it says nothing of. The AP list passes the APs of its page, the approval matrix those of the lines it draws, and its PDF all of them. |
| [marks](functions/marks.md) | `{AP pk: True or False}` for the APs of `entry_ids` that have a BTD/VER number on a payment: True when one of those numbers is on a line of an Obligo list, False when none is. |
| [would_lose](functions/would_lose.md) | `(by_line, by_list)`: two `Counter`s (a pk that costs no AP reads 0) of how many APs stop being marked SCF if that one line, or that one list with all its lines, is deleted. An AP loses the mark when every line that carries one of its BTDs is among the deleted ones. Reads the lines the way `marks` does, every line of every list. |

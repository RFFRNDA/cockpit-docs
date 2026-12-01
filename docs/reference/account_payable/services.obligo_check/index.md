# account_payable.services.obligo_check

Does the BTD of an Obligo line appear on a payment, and on a payment of the same vendor?

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.obligo_check`

## Remarks

Read when the page is drawn and stored nowhere, so a payment ERP gains or a vendor that is merged changes the answer
at once. A payment that is dead still counts, as in `APEntry.btd_vers`: its document is the one people ask about.
A line that names no vendor has none to compare, so it is only ever missing. What it leaves empty (`ObligoLine.gaps`)
is worded here too, since the readers that ask what is odd about a line ask both.

## Classes

| Class | Description |
| :--- | :--- |
| [Verdict](classes/Verdict/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [attach](functions/attach.md) | `lines` (which come with `btd`) as a list, each given its `verdict`: the one way every reader of the lists finds what is odd about them. |
| [check](functions/check.md) | `{line pk: Verdict}` for `lines`, which come with `btd` read. |
| [payments_carrying](functions/payments_carrying.md) | `(check_no, *fields)` of the payments whose Check No may carry one of the BTD `keys` (folded numbers). |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CHUNK](attributes/CHUNK.md) | - |
| [GAP_WHY](attributes/GAP_WHY.md) | - |
| [MISSING](attributes/MISSING.md) | - |
| [OTHER_VENDOR](attributes/OTHER_VENDOR.md) | - |
| [PROBLEMS](attributes/PROBLEMS.md) | - |

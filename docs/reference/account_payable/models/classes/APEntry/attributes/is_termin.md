# is_termin

Whether this AP is paid in pieces: more than one live ERP payment, or more than one installment.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

DEBT: a termin is told by its pieces, not by a number written on the voucher, because ERP keeps no
number that the voucher prefix equals. A number ERP stores for a termin would replace this.

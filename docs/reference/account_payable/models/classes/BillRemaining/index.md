# BillRemaining

What ERP says is left to pay on one vendor bill an AP claims (`account_move.amount_residual`, "Amount Due").

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class BillRemaining
```

## Remarks

It hangs on the claim because it is a fact of the bill the claim stands for, and it changes with every payment
ERP posts while the claim is written once. Only `APEntryLoader._record_bill_remaining` writes it; a bill whose
figure ERP leaves empty has no row.

DEBT: nothing in the database stops a row on a claim that is not a vendor bill, since a CHECK cannot read
another table. The sync cannot make one (its pass reads only the claims of `ERP_BILL_SOURCE`, and those are made
only from vendor bills), so this is about a writer added later. A trigger, or a test that walks every row, removes it.
DEBT: the figure is in the bill's own currency and is shown in the AP's. They matched on every bill of a sample
of 472 (9 Oct 2026) but one. Reading the bill's `currency_id` and keeping the row only when it equals the AP's
removes it.
DEBT: the window does not say when ERP's figure was read, so one from before the last posting looks current
until the next sync. A read time on this row, shown beside the line, removes it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal sisa tagihan vendor yang masih belum terbayar di ERP menurut `account_move.amount_residual`. |
| [claim](attributes/claim.md) | Relasi one-to-one ke `APEntrySource` yang mewakili klaim tagihan vendor terkait. |

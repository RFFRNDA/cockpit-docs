# DeletionPlan

What deleting an AP takes with it (`APEntry.deletion_plan`), read once for the dialog, the delete and the log row.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class DeletionPlan
```

## Remarks

`lines` are its `PaymentBatchLine`s with their proposal, `answers` the `(user id, proposal id)` of every answer on
them, `manual_payments` the `ManualPayment`s on its installments with the installment and who recorded them. The`token` changes when any of those, or the AP's installments, changes.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [answers](attributes/answers.md) | - |
| [lines](attributes/lines.md) | - |
| [manual_payments](attributes/manual_payments.md) | - |
| [manual_total](attributes/manual_total.md) | What the manual payments add up to, in the AP's own currency. |
| [proposals](attributes/proposals.md) | The proposals the lines leave, as ids in ascending order. |
| [token](attributes/token.md) | - |

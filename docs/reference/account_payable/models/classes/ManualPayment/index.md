# ManualPayment

One installment paid outside ERP, as treasury recorded it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ManualPayment
```

## Remarks

An LC or SKBDN is paid in ERP only when the bank debits its document, so
until that debit arrives nothing else tells the cockpit the money went
out; this is the counterpart of an `ErpPayment` in a paid state. Made by`Installment.record_manual_payment`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | - |
| [installment](attributes/installment.md) | - |
| [note](attributes/note.md) | - |
| [paid_on](attributes/paid_on.md) | - |
| [recorded_by](attributes/recorded_by.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [undo](methods/undo.md) | `by`, who proposes payments (Treasury), takes back a payment recorded by mistake. |

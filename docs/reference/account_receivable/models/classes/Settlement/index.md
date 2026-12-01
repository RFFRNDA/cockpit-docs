# Settlement

One ERP partial reconcile as it touches one receivable line.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class Settlement
```

## Remarks

A credit note used against an invoice is one partial touching two tracked lines, so it is two rows here, one per
line. `amount` is signed from the line's side (+ on its debit side, - on its credit side), which makes a line's
remaining `balance - sum(amount)` on an invoice and on a credit note alike, as ERP computes it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [counterpart_date](attributes/counterpart_date.md) | - |
| [counterpart_number](attributes/counterpart_number.md) | - |
| [date](attributes/date.md) | - |
| [kind](attributes/kind.md) | - |
| [line](attributes/line.md) | - |
| [objects](attributes/objects.md) | - |
| [reconcile_id](attributes/reconcile_id.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | - |
| `Meta` | - |

# Invoice

A posted ERP document that opens a receivable: a customer invoice, a credit note, or a receivable entry booked by hand (an opening balance, a manual entry, a receipt not matched to an invoice). One that ERP no longer holds as posted, or an entry that no longer owes anything, is deleted by the sync.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class Invoice
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [currency](attributes/currency.md) | - |
| [customer](attributes/customer.md) | - |
| [date](attributes/date.md) | - |
| [invoice_date](attributes/invoice_date.md) | - |
| [kind](attributes/kind.md) | - |
| [move_id](attributes/move_id.md) | - |
| [number](attributes/number.md) | - |
| [objects](attributes/objects.md) | - |
| [project](attributes/project.md) | - |
| [stage_label](attributes/stage_label.md) | What collecting it last reached, from the `stage` that `followups.latest_stage` annotates. A blank here read as missing data on the list, where the heatmap names the same state stage 0. |
| [stage_number](attributes/stage_number.md) | The number the heatmap draws for `stage_label`: 0 before any follow-up. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | - |
| `Meta` | - |

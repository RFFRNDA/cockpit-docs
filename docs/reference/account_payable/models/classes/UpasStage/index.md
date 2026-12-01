# UpasStage

One stage of the UPAS of a document: the bank pays the seller at `started_on` and the company repays it at `due_on`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class UpasStage
```

## Remarks

A document has as many stages as the sheet has rows for it, each with its own dates. `settled_on` is the day the
company repaid the bank, empty while it is owed; the days a stage runs and the days left are counted when the page
is drawn, since the second changes every day. `document_status` is the Status Dokumen of the stage's own row.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | - |
| [age_days](attributes/age_days.md) | Days from the start to today. Counted when asked, never stored. |
| [days_left](attributes/days_left.md) | Days from today to the due day, negative once it has passed. Counted when asked, never stored. |
| [document](attributes/document.md) | - |
| [document_status](attributes/document_status.md) | - |
| [due_on](attributes/due_on.md) | - |
| [estimated_cost](attributes/estimated_cost.md) | - |
| [length_days](attributes/length_days.md) | Days from the start to the due day. |
| [settled_on](attributes/settled_on.md) | - |
| [settlement_amount](attributes/settlement_amount.md) | - |
| [started_on](attributes/started_on.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

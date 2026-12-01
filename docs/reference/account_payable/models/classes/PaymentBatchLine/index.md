# PaymentBatchLine

One installment proposed in one batch. The AP is `installment.ap_entry`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentBatchLine
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [added_by](attributes/added_by.md) | - |
| [batch](attributes/batch.md) | - |
| [installment](attributes/installment.md) | - |
| [objects](attributes/objects.md) | - |
| [remark](attributes/remark.md) | - |
| [REMARK_LENGTH](attributes/REMARK_LENGTH.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [figures_changed](methods/figures_changed.md) | The amount or due date of these installments changed under the lines that carry them. |
| [forget_review](methods/forget_review.md) | Delete the decisions on the lines of these installments in proposals not yet submitted. |
| [take_out_unsubmitted](methods/take_out_unsubmitted.md) | Take the lines of `installments` out of the proposals not submitted yet, a draft or one under review, and tell the reviewers whose answers went with them, by `notice`; returns the number of lines. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

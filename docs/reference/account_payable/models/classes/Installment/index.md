# Installment

One termin of an `APEntry`: part of its amount, due on a date when it has one.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class Installment
```

## Remarks

`amount` is in the AP's own currency (`APEntry.currency`), the same unit
as `APEntry.amount`. The cap on the sum lives in`APEntry.schedule_installments`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [amount_idr](attributes/amount_idr.md) | - |
| [ap_entry](attributes/ap_entry.md) | - |
| [created_at](attributes/created_at.md) | - |
| [due_date](attributes/due_date.md) | - |
| [erp_state](attributes/erp_state.md) | 'paid', 'taken_back' or '' (see `InstallmentQuerySet.taken_back`): the annotation of `with_erp_state` when the row came with it. |
| [is_paid](attributes/is_paid.md) | An ERP payment realizing it is posted, or treasury recorded it paid outside ERP. |
| [label](attributes/label.md) | - |
| [objects](attributes/objects.md) | - |
| [paying_payments](attributes/paying_payments.md) | The ERP payments tied to this installment, in `payment_id` order: the one tied to it and those that also pay it. |

## Methods

| Method | Description |
| :--- | :--- |
| [amount_idr_from](methods/amount_idr_from.md) | `amount` in IDR at the rate in force on `due_date`, else on the AP's own day; None without a rate. |
| [labels](methods/labels.md) | Installments `ids` as treasury reads them, for an error message. |
| [record_manual_payment](methods/record_manual_payment.md) | `by`, who proposes payments (Treasury), records this installment paid outside ERP. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

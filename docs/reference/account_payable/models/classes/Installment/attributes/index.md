# Attributes (Installment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | - |
| [amount_idr](amount_idr.md) | - | - |
| [ap_entry](ap_entry.md) | - | - |
| [created_at](created_at.md) | - | - |
| [due_date](due_date.md) | - | - |
| [erp_state](erp_state.md) | - | 'paid', 'taken_back' or '' (see `InstallmentQuerySet.taken_back`): the annotation of `with_erp_state` when the row came with it. |
| [is_paid](is_paid.md) | - | An ERP payment realizing it is posted, or treasury recorded it paid outside ERP. |
| [label](label.md) | - | - |
| [objects](objects.md) | - | - |
| [paying_payments](paying_payments.md) | - | The ERP payments tied to this installment, in `payment_id` order: the one tied to it and those that also pay it. |

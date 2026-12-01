# Attributes (Installment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal termin pembayaran dalam mata uang `APEntry` terkait. |
| [amount_idr](amount_idr.md) | - | Properti yang mengonversi nominal termin ke IDR menggunakan kurs pada `due_date` atau tanggal penerimaan AP. |
| [ap_entry](ap_entry.md) | - | Relasi foreign key ke `APEntry` pemilik termin ini. |
| [created_at](created_at.md) | - | Timestamp saat baris termin dibuat. |
| [due_date](due_date.md) | - | Tanggal jatuh tempo opsional termin pembayaran. |
| [erp_state](erp_state.md) | - | 'paid', 'taken_back' or '' (see `InstallmentQuerySet.taken_back`): the annotation of `with_erp_state` when the row came with it. |
| [is_paid](is_paid.md) | - | An ERP payment realizing it is posted, or treasury recorded it paid outside ERP. |
| [label](label.md) | - | Properti yang membentuk teks ringkas termin dari label AP serta tanggal jatuh tempo atau nominalnya. |
| [objects](objects.md) | - | Manager bawaan `Installment` yang menggunakan `InstallmentQuerySet`. |
| [paying_payments](paying_payments.md) | - | The ERP payments tied to this installment, in `payment_id` order: the one tied to it and those that also pay it. |

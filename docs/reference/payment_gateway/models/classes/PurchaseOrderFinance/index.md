# PurchaseOrderFinance

Model pengajuan pembiayaan berbasis Purchase Order (PO) vendor untuk suatu Project.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.models`
- **Bases:** `models.Model`

```python
class PurchaseOrderFinance
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approved_amount](attributes/approved_amount.md) | Nominal pembiayaan PO yang telah disetujui. |
| [created_at](attributes/created_at.md) | Waktu pembuatan pengajuan pembiayaan PO secara otomatis. |
| [credit_facility](attributes/credit_facility.md) | Relasi ForeignKey opsional ke CreditFacility yang menjadi sumber limit pembiayaan PO. |
| [po_amount](attributes/po_amount.md) | Nilai total Purchase Order yang dijadikan dasar pengajuan pembiayaan. |
| [po_number](attributes/po_number.md) | Nomor Purchase Order yang dibiayai. |
| [project](attributes/project.md) | Relasi ForeignKey ke Project yang terkait dengan Purchase Order. |
| [requested_finance_amount](attributes/requested_finance_amount.md) | Nominal pembiayaan PO yang diajukan oleh vendor. |
| [status](attributes/status.md) | Status pengajuan pembiayaan PO sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status pembiayaan PO mulai dari REQUESTED, APPROVED, DISBURSED, SETTLED, hingga REJECTED. |
| [vendor_name](attributes/vendor_name.md) | Nama vendor yang mengajukan pembiayaan PO. |

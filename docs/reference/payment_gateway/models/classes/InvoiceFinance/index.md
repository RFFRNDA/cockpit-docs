# InvoiceFinance

Model pengajuan pembiayaan atas sebuah Invoice menggunakan CreditFacility.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.models`
- **Bases:** `models.Model`

```python
class InvoiceFinance
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approved_amount](attributes/approved_amount.md) | Nominal pembiayaan invoice yang disetujui dari fasilitas kredit. |
| [created_at](attributes/created_at.md) | Waktu pembuatan pengajuan pembiayaan invoice secara otomatis. |
| [credit_facility](attributes/credit_facility.md) | Relasi ForeignKey opsional ke CreditFacility yang menanggung pembiayaan invoice. |
| [invoice](attributes/invoice.md) | Relasi ForeignKey ke Invoice yang diajukan untuk pembiayaan. |
| [requested_amount](attributes/requested_amount.md) | Nominal pembiayaan yang diminta atas invoice terkait. |
| [status](attributes/status.md) | Status pengajuan pembiayaan invoice sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status pembiayaan invoice mulai dari REQUESTED, APPROVED, DISBURSED, REPAID, hingga REJECTED. |

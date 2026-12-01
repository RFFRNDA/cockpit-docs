# Invoice

Model yang merepresentasikan faktur tagihan vendor terhadap suatu Project.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.models`
- **Bases:** `models.Model`

```python
class Invoice
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal nilai tagihan pada invoice. |
| [created_at](attributes/created_at.md) | Waktu pembuatan catatan invoice secara otomatis. |
| [due_date](attributes/due_date.md) | Tanggal jatuh tempo pembayaran invoice. |
| [invoice_number](attributes/invoice_number.md) | Nomor unik identifikasi invoice vendor. |
| [issue_date](attributes/issue_date.md) | Tanggal penerbitan invoice. |
| [project](attributes/project.md) | Relasi ForeignKey ke Project yang terkait dengan tagihan invoice. |
| [status](attributes/status.md) | Status pemrosesan invoice saat ini sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status invoice mulai dari DRAFT, SUBMITTED, APPROVED, PAID, hingga OVERDUE. |
| [vendor_name](attributes/vendor_name.md) | Nama vendor penerbit invoice. |

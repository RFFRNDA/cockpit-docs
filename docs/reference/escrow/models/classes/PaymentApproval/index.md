# PaymentApproval

Model catatan audit persetujuan pembayaran milestone beserta penyetuju, waktu, dan komentarnya.

## Definition

- **Type:** Class
- **Namespace:** `escrow.models`
- **Bases:** `models.Model`

```python
class PaymentApproval
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approved_at](attributes/approved_at.md) | Timestamp waktu pencatatan persetujuan secara otomatis. |
| [approved_by](attributes/approved_by.md) | Relasi ForeignKey ke user autentikasi (`AUTH_USER_MODEL`) yang menyetujui pembayaran milestone. |
| [comments](attributes/comments.md) | Catatan atau komentar opsional dari pihak yang menyetujui pembayaran. |
| [milestone_payment](attributes/milestone_payment.md) | Relasi ForeignKey ke `MilestonePayment` yang disetujui. |

# VerifyMilestoneView

View POST untuk memverifikasi milestone pembayaran yang berstatus `'PENDING'` menjadi `'VERIFIED'`.

## Definition

- **Type:** Class
- **Namespace:** `escrow.views`
- **Bases:** `View`

```python
class VerifyMilestoneView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Mengubah status `MilestonePayment` dari `'PENDING'` menjadi `'VERIFIED'` jika memenuhi syarat, menampilkan pesan status, lalu mengalihkan ke dashboard Escrow. |

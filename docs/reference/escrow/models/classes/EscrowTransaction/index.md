# EscrowTransaction

Model buku besar yang mencatat setiap arus masuk, keluar, atau penyesuaian dana pada `EscrowAccount`.

## Definition

- **Type:** Class
- **Namespace:** `escrow.models`
- **Bases:** `models.Model`

```python
class EscrowTransaction
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal transaksi pada ledger Escrow. |
| [created_at](attributes/created_at.md) | Timestamp waktu pencatatan transaksi Escrow secara otomatis. |
| [description](attributes/description.md) | Deskripsi singkat keterangan transaksi Escrow. |
| [escrow_account](attributes/escrow_account.md) | Relasi ForeignKey ke `EscrowAccount` tempat transaksi dicatat. |
| [investment](attributes/investment.md) | Relasi ForeignKey opsional ke `investment_portfolio.models.Investment` terkait dengan proteksi `RESTRICT`. |
| [milestone_payment](attributes/milestone_payment.md) | Relasi ForeignKey opsional ke `MilestonePayment` terkait dengan proteksi `RESTRICT`. |
| [OUTFLOWS](attributes/OUTFLOWS.md) | Tuple jenis transaksi yang mengurangi saldo Escrow (`RELEASE` dan `REFUND`). |
| [signed_amount](attributes/signed_amount.md) | What this row adds to the pool's balance. |
| [transaction_type](attributes/transaction_type.md) | Jenis transaksi Escrow berdasarkan `TYPE_CHOICES`. |
| [TYPE_CHOICES](attributes/TYPE_CHOICES.md) | Daftar pilihan jenis transaksi Escrow (`DEPOSIT`, `RELEASE`, `REFUND`, `ADJUSTMENT`). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Metadata Django model `EscrowTransaction` yang menetapkan constraint database agar `amount` bernilai positif kecuali pada transaksi `ADJUSTMENT`. |

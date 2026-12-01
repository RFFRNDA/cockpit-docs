# Attributes (EscrowTransaction)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal transaksi pada ledger Escrow. |
| [created_at](created_at.md) | - | Timestamp waktu pencatatan transaksi Escrow secara otomatis. |
| [description](description.md) | - | Deskripsi singkat keterangan transaksi Escrow. |
| [escrow_account](escrow_account.md) | - | Relasi ForeignKey ke `EscrowAccount` tempat transaksi dicatat. |
| [investment](investment.md) | - | Relasi ForeignKey opsional ke `investment_portfolio.models.Investment` terkait dengan proteksi `RESTRICT`. |
| [milestone_payment](milestone_payment.md) | - | Relasi ForeignKey opsional ke `MilestonePayment` terkait dengan proteksi `RESTRICT`. |
| [OUTFLOWS](OUTFLOWS.md) | - | Tuple jenis transaksi yang mengurangi saldo Escrow (`RELEASE` dan `REFUND`). |
| [signed_amount](signed_amount.md) | - | What this row adds to the pool's balance. |
| [transaction_type](transaction_type.md) | - | Jenis transaksi Escrow berdasarkan `TYPE_CHOICES`. |
| [TYPE_CHOICES](TYPE_CHOICES.md) | - | Daftar pilihan jenis transaksi Escrow (`DEPOSIT`, `RELEASE`, `REFUND`, `ADJUSTMENT`). |

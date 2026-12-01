# Attributes (Dividend)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal dividen yang dicatat untuk investor. |
| [created_at](created_at.md) | - | Timestamp waktu pencatatan dividen secara otomatis. |
| [investment_project](investment_project.md) | - | Relasi ForeignKey ke `InvestmentProject` sumber dividen. |
| [investor](investor.md) | - | Relasi ForeignKey ke `Investor` penerima dividen. |
| [payment_date](payment_date.md) | - | Tanggal pembayaran atau jadwal pembayaran dividen. |
| [status](status.md) | - | Status pembayaran dividen berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'PENDING'. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status pembayaran dividen (`PENDING`, `PAID`). |

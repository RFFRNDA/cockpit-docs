# Attributes (WalletEntry)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ADJUSTMENT](ADJUSTMENT.md) | - | Konstanta string `'ADJUSTMENT'` untuk baris mutasi penyesuaian saldo wallet. |
| [amount](amount.md) | - | Nominal mutasi wallet bertanda (positif untuk kredit, negatif untuk debit) dalam `wallet_currency` investor. |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan baris mutasi wallet secara otomatis. |
| [DEPOSIT](DEPOSIT.md) | - | Konstanta string `'DEPOSIT'` untuk baris mutasi setoran dana ke wallet. |
| [INVESTMENT](INVESTMENT.md) | - | Konstanta string `'INVESTMENT'` untuk baris mutasi debit akibat investasi. |
| [investment](investment_2.md) | - | Relasi OneToOne opsional ke `Investment` terkait yang wajib terisi hanya saat `kind` bernilai `'INVESTMENT'` dengan proteksi PROTECT. |
| [investor](investor.md) | - | Relasi ForeignKey ke `Investor` pemilik wallet dengan proteksi PROTECT. |
| [kind](kind.md) | - | Jenis mutasi wallet berdasarkan `KIND_CHOICES`. |
| [KIND_CHOICES](KIND_CHOICES.md) | - | Daftar pilihan jenis mutasi wallet (`OPENING`, `DEPOSIT`, `INVESTMENT`, `ADJUSTMENT`). |
| [OPENING](OPENING.md) | - | Konstanta string `'OPENING'` untuk baris mutasi saldo awal wallet. |

# Attributes (Investment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal dana yang ditempatkan dalam investasi. |
| [created_at](created_at.md) | - | Timestamp waktu pencatatan investasi secara otomatis. |
| [investment_project](investment_project.md) | - | Relasi ForeignKey ke `InvestmentProject` tujuan investasi dengan proteksi PROTECT. |
| [investment_round](investment_round.md) | - | Relasi ForeignKey opsional ke `InvestmentRound` terkait dengan perilaku `SET_NULL` saat round dihapus. |
| [investor](investor.md) | - | Relasi ForeignKey ke `Investor` pemilik investasi. |
| [shares](shares.md) | - | Percent of the campaign's funding target this investment holds (1.5 is 1.5%). |

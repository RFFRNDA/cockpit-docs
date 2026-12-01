# Attributes (FundingAdjustment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal penyesuaian dana bertanda (signed) yang dihitung ke total pendanaan campaign. |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan baris penyesuaian dana secara otomatis. |
| [investment_project](investment_project.md) | - | Relasi ForeignKey ke `InvestmentProject` yang menerima penyesuaian dana dengan proteksi PROTECT. |
| [investment_round](investment_round.md) | - | Relasi ForeignKey opsional ke `InvestmentRound` terkait dengan perilaku `SET_NULL` saat round dihapus. |
| [reason](reason.md) | - | Keterangan teks mengenai alasan penyesuaian dana atau angka tersimpan yang direkonsiliasi. |

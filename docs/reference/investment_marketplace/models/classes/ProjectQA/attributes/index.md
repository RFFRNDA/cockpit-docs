# Attributes (ProjectQA)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [answer_text](answer_text.md) | - | Teks jawaban opsional terhadap pertanyaan pada sesi tanya jawab campaign. |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan pertanyaan secara otomatis. |
| [investment_project](investment_project.md) | - | Relasi ForeignKey ke `InvestmentProject` tempat pertanyaan diajukan. |
| [investor](investor.md) | - | Relasi ForeignKey opsional ke `Investor` yang mengajukan pertanyaan dengan perilaku `SET_NULL` saat profil dihapus. |
| [question_text](question_text.md) | - | Teks pertanyaan yang diajukan pada halaman campaign. |
| [updated_at](updated_at.md) | - | Timestamp waktu pembaruan terakhir entri tanya jawab secara otomatis. |

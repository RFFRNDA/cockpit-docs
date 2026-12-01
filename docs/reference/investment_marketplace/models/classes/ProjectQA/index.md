# ProjectQA

A question on a campaign. Whoever answers speaks for the campaign's vendor, read from the campaign.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class ProjectQA
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [answer_text](attributes/answer_text.md) | Teks jawaban opsional terhadap pertanyaan pada sesi tanya jawab campaign. |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan pertanyaan secara otomatis. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke `InvestmentProject` tempat pertanyaan diajukan. |
| [investor](attributes/investor.md) | Relasi ForeignKey opsional ke `Investor` yang mengajukan pertanyaan dengan perilaku `SET_NULL` saat profil dihapus. |
| [question_text](attributes/question_text.md) | Teks pertanyaan yang diajukan pada halaman campaign. |
| [updated_at](attributes/updated_at.md) | Timestamp waktu pembaruan terakhir entri tanya jawab secara otomatis. |

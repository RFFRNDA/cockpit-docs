# AISuggestion

Model yang menyimpan saran mitigasi risiko berbasis AI dan tingkat kepercayaannya untuk sebuah InvestmentProject.

## Definition

- **Type:** Class
- **Namespace:** `risk_engine.models`
- **Bases:** `models.Model`

```python
class AISuggestion
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [confidence_level](attributes/confidence_level.md) | Persentase tingkat kepercayaan model AI terhadap saran mitigasi yang dihasilkan. |
| [created_at](attributes/created_at.md) | Waktu pencatatan saat saran AI pertama kali dibuat secara otomatis. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke InvestmentProject yang menjadi sasaran saran mitigasi AI. |
| [mitigation_action](attributes/mitigation_action.md) | Teks tindakan mitigasi yang direkomendasikan untuk menindaklanjuti risiko proyek. |
| [suggestion_text](attributes/suggestion_text.md) | Isi teks peringatan dan saran penyesuaian proyek yang dihasilkan oleh AI. |

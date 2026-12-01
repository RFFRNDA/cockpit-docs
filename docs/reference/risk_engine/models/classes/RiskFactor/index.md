# RiskFactor

Model yang menyimpan faktor risiko spesifik beserta skor dampak dan deskripsinya pada suatu RiskAssessment.

## Definition

- **Type:** Class
- **Namespace:** `risk_engine.models`
- **Bases:** `models.Model`

```python
class RiskFactor
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [description](attributes/description.md) | Deskripsi rincian mengenai faktor risiko yang memengaruhi penilaian. |
| [impact_score](attributes/impact_score.md) | Skor tingkat keparahan dampak faktor risiko pada skala hingga 10. |
| [name](attributes/name.md) | Nama faktor risiko yang teridentifikasi pada penilaian risiko. |
| [risk_assessment](attributes/risk_assessment.md) | Relasi ForeignKey ke RiskAssessment induk yang menaungi faktor risiko ini. |

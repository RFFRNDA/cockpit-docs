# TriggerRiskReassessmentView

View untuk memicu simulasi penilaian ulang Risk Scoring proyek dan membuat saran AI baru bila risiko tertinggi melebihi ambang batas.

## Definition

- **Type:** Class
- **Namespace:** `risk_engine.views`
- **Bases:** `View`

```python
class TriggerRiskReassessmentView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Membuat RiskAssessment baru dengan skor acak berbasis penilaian terakhir, membuat AISuggestion bila risiko tertinggi melebihi 35, lalu mengarahkan ke dashboard. |

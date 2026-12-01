# risk_engine.models

Model basis data untuk penilaian risiko (Risk Scoring) proyek, faktor risiko, dan saran mitigasi AI.

## Definition

- **Type:** Module
- **Module:** Risk Engine
- **Namespace:** `risk_engine.models`

## Classes

| Class | Description |
| :--- | :--- |
| [AISuggestion](classes/AISuggestion/index.md) | Model yang menyimpan saran mitigasi risiko berbasis AI dan tingkat kepercayaannya untuk sebuah InvestmentProject. |
| [RiskAssessment](classes/RiskAssessment/index.md) | One run of the risk engine. A project's risk history is its assessments by date. |
| [RiskFactor](classes/RiskFactor/index.md) | Model yang menyimpan faktor risiko spesifik beserta skor dampak dan deskripsinya pada suatu RiskAssessment. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [RATING_CEILINGS](attributes/RATING_CEILINGS.md) | Daftar batas atas eksklusif nilai overall_score untuk memetakan peringkat huruf Risk Scoring mulai AAA hingga B sebelum peringkat C. |

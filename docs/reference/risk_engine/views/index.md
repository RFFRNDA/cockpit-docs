# risk_engine.views

View Django untuk menampilkan dashboard risiko dan memicu penilaian ulang Risk Scoring proyek.

## Definition

- **Type:** Module
- **Module:** Risk Engine
- **Namespace:** `risk_engine.views`

## Classes

| Class | Description |
| :--- | :--- |
| [RiskDashboardView](classes/RiskDashboardView/index.md) | TemplateView untuk menampilkan dashboard penilaian risiko terbaru per proyek dan daftar saran mitigasi AI. |
| [TriggerRiskReassessmentView](classes/TriggerRiskReassessmentView/index.md) | View untuk memicu simulasi penilaian ulang Risk Scoring proyek dan membuat saran AI baru bila risiko tertinggi melebihi ambang batas. |

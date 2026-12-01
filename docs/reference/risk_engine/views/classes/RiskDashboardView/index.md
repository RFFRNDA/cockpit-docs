# RiskDashboardView

TemplateView untuk menampilkan dashboard penilaian risiko terbaru per proyek dan daftar saran mitigasi AI.

## Definition

- **Type:** Class
- **Namespace:** `risk_engine.views`
- **Bases:** `TemplateView`

```python
class RiskDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML 'risk_engine/dashboard.html' yang dirender untuk halaman dashboard Risk Engine. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyiapkan konteks template berisi daftar RiskAssessment terbaru per InvestmentProject dan AISuggestion terurut dari yang terbaru. |

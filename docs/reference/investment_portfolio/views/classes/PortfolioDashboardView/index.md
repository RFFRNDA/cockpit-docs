# PortfolioDashboardView

TemplateView yang menampilkan dashboard Portfolio investor mencakup ringkasan investasi, dividen, riwayat imbal hasil, dan rata-rata estimasi ROI.

## Definition

- **Type:** Class
- **Namespace:** `investment_portfolio.views`
- **Bases:** `TemplateView`

```python
class PortfolioDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender untuk dashboard Portfolio. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menghitung total investasi, total dividen dibayar dan tertunda, rata-rata tertimbang `roi_estimation`, serta `roi_history` dari `returns_by_project()` untuk context template. |

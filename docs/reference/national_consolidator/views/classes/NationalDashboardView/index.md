# NationalDashboardView

TemplateView dashboard konsolidasi nasional yang menampilkan KPI proyek, kurva S rata-rata, kendala, permintaan BoD, dan milestone pembelian.

## Definition

- **Type:** Class
- **Namespace:** `national_consolidator.views`
- **Bases:** `TemplateView`

```python
class NationalDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML national_consolidator/dashboard.html untuk halaman dashboard. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Memastikan pemetaan proyek yang belum terdaftar, menerapkan filter, serta menyusun KPI, S-curve, obstacle, BoD request, dan purchasing milestones. |

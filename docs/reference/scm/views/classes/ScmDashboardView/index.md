# ScmDashboardView

TemplateView halaman utama dashboard SCM.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `TemplateView`

```python
class ScmDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender oleh `ScmDashboardView` (`'scm/dashboard.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyisipkan JSON proyek, katalog, vendor, matriks kandidat, serta kosakata filter ke context dashboard SCM. |

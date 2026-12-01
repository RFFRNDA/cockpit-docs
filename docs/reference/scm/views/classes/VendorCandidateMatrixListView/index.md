# VendorCandidateMatrixListView

TemplateView untuk menampilkan dan menyaring daftar `VendorCandidateMatrix` secara terpaginasi di server.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `TemplateView`

```python
class VendorCandidateMatrixListView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender oleh `VendorCandidateMatrixListView` (`'scm/matrix_list.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menerapkan filter pencarian, kategori, mata uang, band lead time, dan paginasi pada `VendorCandidateMatrix` beserta data pendukungnya. |

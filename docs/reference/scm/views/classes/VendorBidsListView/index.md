# VendorBidsListView

TemplateView untuk menampilkan daftar penawaran vendor beserta status negosiasi, deal, dan PO.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `TemplateView`

```python
class VendorBidsListView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender oleh `VendorBidsListView` (`'scm/bids_list.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyiapkan JSON proyek, komponen, vendor, matriks kandidat, dan seluruh daftar bid untuk halaman daftar bid. |

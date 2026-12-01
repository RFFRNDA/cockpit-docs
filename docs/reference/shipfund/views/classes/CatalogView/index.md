# CatalogView

ListView untuk menampilkan katalog penawaran campaign yang sudah lolos peninjauan beserta ringkasan pendanaan dan filter tipe skema.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ListView`

```python
class CatalogView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel konteks 'campaigns' yang menampung daftar campaign di template katalog. |
| [model](attributes/model.md) | Kelas model Campaign yang ditampilkan di katalog. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/catalog.html' yang dirender untuk halaman katalog. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menghitung total target, total dana terkumpul, jumlah campaign aktif tanpa status BATAL, jumlah investor, pilihan skema, dan status profil investor aktif. |
| [get_queryset](methods/get_queryset.md) | Mengembalikan daftar Campaign di luar status BELUM_DITAWARKAN dengan prioritas campaign AKTIF terlebih dahulu dan dukungan filter parameter GET skema. |

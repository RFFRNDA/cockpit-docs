# InvestorDeleteView

DeleteView admin dengan `RefuseProtectedDeleteMixin` untuk menghapus `Investor` atau menolak penghapusan jika masih memiliki relasi terproteksi.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `RefuseProtectedDeleteMixin`, `DeleteView`

```python
class InvestorDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `Investor`. |
| [success_url](attributes/success_url.md) | URL tujuan redirect bawaan setelah penghapusan investor atau saat penghapusan ditolak, mengarah ke daftar admin investor. |
| [template_name](attributes/template_name.md) | Path template HTML konfirmasi penghapusan profil investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `mock_investor` ke context template halaman konfirmasi hapus investor. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL redirect dari field POST `next` yang aman melalui `posted_next()` atau fallback ke `success_url` bawaan. |

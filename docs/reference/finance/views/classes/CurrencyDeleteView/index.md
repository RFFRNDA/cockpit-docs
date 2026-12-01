# CurrencyDeleteView

Class-based `DeleteView` untuk menghapus `Currency` lalu mengalihkan ke `next` atau daftar mata uang.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `DeleteView`

```python
class CurrencyDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model Django target yang dihapus oleh `CurrencyDeleteView` (`Currency`). |
| [success_url](attributes/success_url.md) | URL fallback pengalihan setelah penghapusan mata uang berhasil (`finance:currency_list`). |
| [template_name](attributes/template_name.md) | Path template konfirmasi penghapusan untuk `CurrencyDeleteView` (`'finance/generic_confirm_delete.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `cancel_url` menuju daftar mata uang ke dalam konteks template. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL tujuan dari `posted_next` jika ada atau fallback ke `super().get_success_url()`. |

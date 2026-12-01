# CurrencyUpdateView

Class-based `UpdateView` untuk memperbarui `Currency` memakai `CurrencyForm` dan kembali ke daftar mata uang.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `UpdateView`

```python
class CurrencyUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form `CurrencyForm` yang dipakai untuk menyunting mata uang. |
| [model](attributes/model.md) | Model Django target yang diperbarui oleh `CurrencyUpdateView` (`Currency`). |
| [success_url](attributes/success_url.md) | URL tujuan pengalihan setelah pembaruan mata uang berhasil (`finance:currency_list`). |
| [template_name](attributes/template_name.md) | Path template formulir generik untuk `CurrencyUpdateView` (`'finance/generic_form.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `title` dan `cancel_url` menuju daftar mata uang ke dalam konteks template. |

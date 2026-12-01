# CurrencyCreateView

Class-based `CreateView` untuk menambahkan `Currency` baru memakai `CurrencyForm` dan kembali ke daftar mata uang.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `CreateView`

```python
class CurrencyCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form `CurrencyForm` yang dipakai untuk menambah mata uang. |
| [model](attributes/model.md) | Model Django target yang dibuat oleh `CurrencyCreateView` (`Currency`). |
| [success_url](attributes/success_url.md) | URL tujuan pengalihan setelah pembuatan mata uang berhasil (`finance:currency_list`). |
| [template_name](attributes/template_name.md) | Path template formulir generik untuk `CurrencyCreateView` (`'finance/generic_form.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `title` dan `cancel_url` menuju daftar mata uang ke dalam konteks template. |

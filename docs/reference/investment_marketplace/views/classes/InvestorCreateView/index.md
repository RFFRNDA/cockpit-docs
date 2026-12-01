# InvestorCreateView

CreateView admin untuk membuat profil `Investor` baru.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `CreateView`

```python
class InvestorCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form Django yang digunakan untuk pembuatan profil investor, yaitu `InvestorForm`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `Investor`. |
| [success_url](attributes/success_url.md) | URL tujuan redirect setelah pembuatan profil investor berhasil, mengarah ke daftar admin investor. |
| [template_name](attributes/template_name.md) | Path template HTML yang digunakan untuk form pembuatan profil investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman `'Add New Investor Profile'` dan `mock_investor` ke context template. |

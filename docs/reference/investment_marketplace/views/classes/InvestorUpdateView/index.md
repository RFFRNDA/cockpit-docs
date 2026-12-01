# InvestorUpdateView

UpdateView admin untuk menyunting profil dan `kyc_status` milik `Investor`.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `UpdateView`

```python
class InvestorUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form Django yang digunakan untuk pembaruan profil investor, yaitu `InvestorEditForm`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `Investor`. |
| [success_url](attributes/success_url.md) | URL tujuan redirect setelah pembaruan profil investor berhasil, mengarah ke daftar admin investor. |
| [template_name](attributes/template_name.md) | Path template HTML yang digunakan untuk form penyuntingan profil investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman penyuntingan profil investor dan `mock_investor` ke context template. |

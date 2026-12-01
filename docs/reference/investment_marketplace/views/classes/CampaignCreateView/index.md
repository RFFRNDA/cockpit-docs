# CampaignCreateView

CreateView admin untuk membuat campaign `InvestmentProject` baru.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `CreateView`

```python
class CampaignCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form Django yang digunakan untuk pembuatan campaign, yaitu `InvestmentProjectForm`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `InvestmentProject`. |
| [success_url](attributes/success_url.md) | URL tujuan redirect setelah pembuatan campaign berhasil, mengarah ke daftar admin campaign. |
| [template_name](attributes/template_name.md) | Path template HTML yang digunakan untuk form pembuatan dan penyuntingan campaign. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman `'Add New Investment Campaign'` dan `mock_investor` ke context template. |

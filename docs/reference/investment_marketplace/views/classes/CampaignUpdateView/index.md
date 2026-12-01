# CampaignUpdateView

UpdateView admin untuk menyunting data dan status campaign `InvestmentProject`.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `UpdateView`

```python
class CampaignUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form Django yang digunakan untuk pembaruan campaign, yaitu `InvestmentProjectEditForm`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `InvestmentProject`. |
| [success_url](attributes/success_url.md) | URL tujuan redirect setelah pembaruan campaign berhasil, mengarah ke daftar admin campaign. |
| [template_name](attributes/template_name.md) | Path template HTML yang digunakan untuk form pembaruan campaign. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman penyuntingan campaign dan `mock_investor` ke context template. |

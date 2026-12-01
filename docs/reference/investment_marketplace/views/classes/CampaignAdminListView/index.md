# CampaignAdminListView

ListView admin untuk menampilkan daftar seluruh campaign `InvestmentProject` beserta total pendanaan teranotasi.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `ListView`

```python
class CampaignAdminListView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel context template untuk daftar campaign admin, yaitu `'campaigns'`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `InvestmentProject`. |
| [queryset](attributes/queryset.md) | Queryset dasar `InvestmentProject` yang sudah menyertakan anotasi total pendanaan melalui `with_funding()`. |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender untuk halaman daftar admin campaign. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `mock_investor` dari sesi aktif ke dalam context template daftar admin campaign. |

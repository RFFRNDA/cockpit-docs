# MarketplaceDashboardView

ListView Marketplace yang menampilkan daftar campaign `InvestmentProject` beserta filter status, risiko, pencarian teks, dan statistik pendanaan.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `ListView`

```python
class MarketplaceDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel context template untuk daftar campaign, yaitu `'campaigns'`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `InvestmentProject`. |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender untuk halaman dashboard Marketplace. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan ringkasan total target, total dana terkumpul, jumlah campaign aktif/terdanai penuh, serta daftar investor simulasi ke context template. |
| [get_queryset](methods/get_queryset.md) | Menyusun queryset `InvestmentProject` dengan anotasi pendanaan serta menerapkan filter parameter `status`, `risk`, dan `q`. |

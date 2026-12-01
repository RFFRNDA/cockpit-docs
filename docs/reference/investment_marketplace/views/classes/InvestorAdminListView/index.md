# InvestorAdminListView

ListView admin untuk menampilkan daftar seluruh profil `Investor`.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `ListView`

```python
class InvestorAdminListView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel context template untuk daftar investor admin, yaitu `'investors'`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `Investor`. |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender untuk halaman daftar admin investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `mock_investor` ke context template daftar admin investor. |

# EscrowDashboardView

TemplateView yang menampilkan dashboard Escrow berisi daftar akun Escrow dengan saldo teranotasi, milestone pembayaran, dan riwayat transaksi.

## Definition

- **Type:** Class
- **Namespace:** `escrow.views`
- **Bases:** `TemplateView`

```python
class EscrowDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender untuk dashboard Escrow. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `accounts` dengan anotasi `ledger_balance`, `milestones`, `transactions`, serta `total_held` ke context template dashboard Escrow. |

# PaymentsDashboardView

TemplateView untuk menampilkan dashboard Payment Gateway yang merangkum transaksi, invoice, fasilitas kredit, pembiayaan, dan proyek.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.views`
- **Bases:** `TemplateView`

```python
class PaymentsDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML 'payment_gateway/dashboard.html' yang dirender untuk halaman dashboard Payment Gateway. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyiapkan konteks template berisi daftar PaymentTransaction, Invoice, CreditFacility, PurchaseOrderFinance, InvoiceFinance, dan Project. |

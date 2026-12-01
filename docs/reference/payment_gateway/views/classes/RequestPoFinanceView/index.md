# RequestPoFinanceView

View untuk memproses permintaan pengajuan pembiayaan Purchase Order baru oleh vendor.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.views`
- **Bases:** `View`

```python
class RequestPoFinanceView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi input nominal PO dan pengajuan, mencari Project serta CreditFacility opsional, lalu menyimpan PurchaseOrderFinance berstatus REQUESTED. |

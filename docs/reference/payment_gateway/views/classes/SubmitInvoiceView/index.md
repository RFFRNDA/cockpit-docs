# SubmitInvoiceView

View untuk memproses pengiriman invoice baru dari vendor ke galangan.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.views`
- **Bases:** `View`

```python
class SubmitInvoiceView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi nominal tagihan, membuat nomor invoice acak, lalu menyimpan Invoice berstatus SUBMITTED dengan jatuh tempo 60 hari dari hari ini. |

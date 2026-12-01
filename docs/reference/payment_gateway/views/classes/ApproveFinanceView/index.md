# ApproveFinanceView

Approve a financing request. Its approved amount counts against its facility's`used_amount` through the `credit_facility` FK, so a request without one is refused.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.views`
- **Bases:** `View`

```python
class ApproveFinanceView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi tipe pembiayaan PO atau INVOICE, mengunci baris secara atomik, menolak bila bukan REQUESTED atau tanpa credit_facility, lalu menyetujui nominalnya dan memperbarui status invoice terkait. |

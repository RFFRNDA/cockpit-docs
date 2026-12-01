# post

Memvalidasi tipe pembiayaan PO atau INVOICE, mengunci baris secara atomik, menolak bila bukan REQUESTED atau tanpa credit_facility, lalu menyetujui nominalnya dan memperbarui status invoice terkait.

## Definition

- **Type:** Method
- **Namespace:** `payment_gateway.views`
- **Class:** `ApproveFinanceView`

```python
def post(request, pk)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

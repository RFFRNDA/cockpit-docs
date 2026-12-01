# post

Menjalankan pencairan dana melalui `escrow_account.release(milestone)` dan mencatat `PaymentApproval` dalam transaksi atomik, lalu mengalihkan ke dashboard Escrow.

## Definition

- **Type:** Method
- **Namespace:** `escrow.views`
- **Class:** `ApproveMilestonePaymentView`

```python
def post(request, pk)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

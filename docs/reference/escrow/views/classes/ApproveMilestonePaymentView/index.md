# ApproveMilestonePaymentView

Release a milestone's amount from escrow. The package it pays for reads DISBURSED through its FK.

## Definition

- **Type:** Class
- **Namespace:** `escrow.views`
- **Bases:** `View`

```python
class ApproveMilestonePaymentView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Menjalankan pencairan dana melalui `escrow_account.release(milestone)` dan mencatat `PaymentApproval` dalam transaksi atomik, lalu mengalihkan ke dashboard Escrow. |

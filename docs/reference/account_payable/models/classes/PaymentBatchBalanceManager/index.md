# PaymentBatchBalanceManager

Manager kustom untuk `PaymentBatchBalance` yang selalu melakukan `select_related` pada mata uang, pencatat, dan sumber saldo.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Manager`

```python
class PaymentBatchBalanceManager
```

## Methods

| Method | Description |
| :--- | :--- |
| [get_queryset](methods/get_queryset.md) | Mengembalikan queryset `PaymentBatchBalance` yang telah digabungkan dengan relasi `balance__currency`, `balance__entered_by`, dan `balance__source`. |

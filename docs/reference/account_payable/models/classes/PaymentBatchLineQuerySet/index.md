# PaymentBatchLineQuerySet

GuardedQuerySet kustom untuk `PaymentBatchLine` yang menyediakan filter baris dengan keputusan berbeda antar penilai.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `GuardedQuerySet`

```python
class PaymentBatchLineQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [disputed](methods/disputed.md) | Lines on which two people answered differently, one approving and another rejecting. |

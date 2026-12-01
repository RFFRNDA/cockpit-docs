# record_manual_payment

`by`, who proposes payments (Treasury), records this installment paid outside ERP.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `Installment`

```python
def record_manual_payment(by, paid_on, note='')
```

## Remarks

Only for an AP with no ERP payment (ERP says paid for the others), only
once the CEO approved the installment in a finalized batch, and once.
The installment row lock keeps two clicks from recording it twice.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `paid_on` | - | - |
| `note` | - | `''` |

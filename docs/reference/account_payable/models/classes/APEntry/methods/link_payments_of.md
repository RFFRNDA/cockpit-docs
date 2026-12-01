# link_payments_of

`link_payments` for each of the payables `ids`: the payments, then the free installments, read once for all of them.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def link_payments_of(ids)
```

## Remarks

What `ErpPayment.link_installment` does for one payment, done for all of them: an installment tied here is no
longer free for the payments after it, of the same payable. A payment is tied only to an installment of its own
payable, so one payable never changes what another finds free.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `ids` | - | - |

# stands_out_in

Whether this payment's state is worth a badge on a line of a proposal in `batch_status`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `ErpPayment`

```python
def stands_out_in(batch_status)
```

## Remarks

A line of a proposal is a payable that is still owed, so its payment is a draft until ERP posts it, and every
row of the proposal would carry the same word; the badge is for the payment that is anything else (paid
while the proposal is still being answered, cancelled, reversed, deleted, a status not recognised). A
recorded proposal is the one whose payments are posted: there a draft is the odd one. The one rule for the
approval matrix; the other pages that write a payment's badge keep writing it always.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `batch_status` | - | - |

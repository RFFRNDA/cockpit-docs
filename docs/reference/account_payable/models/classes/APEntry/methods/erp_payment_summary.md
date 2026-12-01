# erp_payment_summary

What the ERP payments add up to per state, as `ErpStateTotal`s: known states first, then the rest.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def erp_payment_summary(untied=False)
```

## Remarks

One grouped query whatever the number of payments, so an AP with
hundreds of them is summarised without reading them. `untied` counts
only the payments that pay no installment.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `untied` | - | `False` |

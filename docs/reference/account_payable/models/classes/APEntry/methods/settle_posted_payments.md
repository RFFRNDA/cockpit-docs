# settle_posted_payments

`apply_ties` for the posted payments of this AP that pay nothing: ERP paid them, so they need no confirming.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def settle_posted_payments(by, only=None)
```

## Remarks

For a list of payment numbers Treasury sends (`services.batch_import`), whose posted payments are money out
already; `only` is the numbers on the list, and another posted payment is left for the AP's page. A payment
not posted is left there too, where its tie waits for Treasury.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `only` | - | `None` |

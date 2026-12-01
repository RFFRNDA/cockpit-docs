# prime_opening_balances

Read what the drafts among `batches` take for today once, so a list costs a few queries and not a few per draft. The caller prefetches `balance_pins`. With two drafts nothing is taken, so nothing is read for them.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def prime_opening_balances(batches)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `batches` | - | - |

# prime_week_ordinals

Work out `week_ordinal` of every submitted batch in `batches` with no query.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def prime_week_ordinals(batches)
```

## Remarks

`batches` must hold every submitted batch of the weeks it spans (the proposal list loads them all): the
order of one week is read from its own members.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `batches` | - | - |

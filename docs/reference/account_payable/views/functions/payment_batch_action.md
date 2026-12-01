# payment_batch_action

Every state change of one batch, chosen by the `action` field.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def payment_batch_action(request, pk)
```

## Remarks

The acting person is always the one that acts: a decision lands in
that person's own column, whatever else the form says.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

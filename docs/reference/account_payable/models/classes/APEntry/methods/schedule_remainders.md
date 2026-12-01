# schedule_remainders

`schedule_installments([(amount, None)])` for each AP of `splits`, `{pk: amount}`; returns the installments made, in key order.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def schedule_remainders(splits)
```

## Remarks

Refuses what the call per AP refused, for the first AP in key order that it refuses. The APs are locked together,
in key order, and read once, so the statements do not follow the number of APs.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `splits` | - | - |

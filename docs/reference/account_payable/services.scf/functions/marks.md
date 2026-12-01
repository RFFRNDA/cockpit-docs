# marks

`{AP pk: True or False}` for the APs of `entry_ids` that have a BTD/VER number on a payment: True when one of those numbers is on a line of an Obligo list, False when none is.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.scf`

```python
def marks(entry_ids)
```

## Remarks

An AP with no number is not in it, since nothing says either way, and nothing is said at all while no Obligo list
has a line, or every AP would read as not financed before the first list is pasted.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entry_ids` | - | - |

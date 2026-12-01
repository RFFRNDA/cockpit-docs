# payments_carrying

`(check_no, *fields)` of the payments whose Check No may carry one of the BTD `keys` (folded numbers).

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.obligo_check`

```python
def payments_carrying(keys, *fields)
```

## Remarks

One query per `CHUNK` distinct sequence numbers. The query only narrows to the Check No texts that hold`<sequence>/VER/`; whether one of them holds the very number is for the caller to decide, on the folded spelling.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `keys` | - | - |
| `fields` | - | `()` |

# rule_in_force

The row of `rows` (tuples whose first item is the day the rule starts, oldest first) that holds on `day`, None before the first.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.models`

```python
def rule_in_force(rows, day)
```

## Remarks

A rule holds until the next one starts, as `AgingRule` and `AnswerDeadline` both say.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rows` | - | - |
| `day` | - | - |

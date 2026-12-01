# due_for

`(due_at, rule)` for a column held by `role_ids` of a proposal submitted at `submitted_at`: the earliest of the moments the roles are due, and the row of `rules` that gave it. `(None, None)` when no rule covers it.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `AnswerDeadline`

```python
def due_for(submitted_at, rules, role_ids=())
```

## Remarks

`rules` is `AnswerDeadline.rules()`, for a caller asking about many columns.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `submitted_at` | - | - |
| `rules` | - | - |
| `role_ids` | - | `()` |

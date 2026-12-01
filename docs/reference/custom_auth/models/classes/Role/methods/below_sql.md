# below_sql

Subquery of the ids `seeds` (a SELECT of role ids) names and of every role under them, at any depth.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def below_sql(seeds, params=())
```

## Remarks

UNION, not UNION ALL, drops an id met twice, so a cycle written around the checks ends the walk.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `seeds` | - | - |
| `params` | - | `()` |

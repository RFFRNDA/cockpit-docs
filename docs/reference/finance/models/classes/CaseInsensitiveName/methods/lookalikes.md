# lookalikes

`[(name, [names it looks like])]`: each of `names` (each once, as `named` would make it) that is no row yet and is alike a row that exists, or alike a name before it in `names`, the closest first. A pair of new names is one question, asked of the later one.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `CaseInsensitiveName`

```python
def lookalikes(names)
```

## Remarks

A new name is a row of its own once saved, so one that is a slip of a name Treasury already counts under makes a
second row that the balances of the first never follow.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `names` | - | - |

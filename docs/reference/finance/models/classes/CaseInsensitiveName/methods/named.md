# named

The row `name` stands for, made when none has it; None for a blank name.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `CaseInsensitiveName`

```python
def named(name)
```

## Remarks

`get_or_create` falls back to a read when a second request made the same name first, which the unique
constraint on the lower-cased name turns into an error instead of a second row.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `name` | - | - |

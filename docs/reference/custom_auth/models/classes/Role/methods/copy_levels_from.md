# copy_levels_from

Give this role the levels `source` resolves to, module by module.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def copy_levels_from(source)
```

## Remarks

Levels, not rows: copying rows would also copy what `source` inherits
from its own parent as if this role had written it. Keys come sorted,
so a module is copied before its scopes and a scope that follows its
module in `source` writes nothing here either.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `source` | - | - |

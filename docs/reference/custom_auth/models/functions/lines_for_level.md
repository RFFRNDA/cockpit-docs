# lines_for_level

(action, effect) rows one layer needs so that, over a layer resolving to`inherited`, the pair resolves to `level`.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def lines_for_level(level, inherited)
```

## Remarks

The inverse of `CustomUser._putuskan`, and shared by both layers that sit on
top of another: a variant role over its parent, and a user's grants over
their role. A level equal to the one below writes nothing, so the module
keeps following it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `level` | - | - |
| `inherited` | - | - |

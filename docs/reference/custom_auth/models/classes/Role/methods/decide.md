# decide

True, False, or None when neither this role nor its parent says anything.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def decide(app_name, diminta)
```

## Remarks

Same order as the role layers of `CustomUser.can()`: the scope through
the whole chain, then its module.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |
| `diminta` | - | - |

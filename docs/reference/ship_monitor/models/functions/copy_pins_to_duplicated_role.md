# copy_pins_to_duplicated_role

A role made by Duplicate starts with the pins of the role it copies.

## Definition

- **Type:** Function
- **Namespace:** `ship_monitor.models`

```python
def copy_pins_to_duplicated_role(sender, source, target, **kwargs)
```

## Remarks

Connected to `custom_auth.models.role_duplicated` in `ShipMonitorConfig.ready`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `sender` | - | - |
| `source` | - | - |
| `target` | - | - |
| `kwargs` | - | `{}` |

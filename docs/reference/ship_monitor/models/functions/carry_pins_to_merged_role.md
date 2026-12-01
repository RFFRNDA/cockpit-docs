# carry_pins_to_merged_role

The holders of a merged role keep its pins: they go to `target`, the lower order winning where it pins the node too.

## Definition

- **Type:** Function
- **Namespace:** `ship_monitor.models`

```python
def carry_pins_to_merged_role(sender, source, target, **kwargs)
```

## Remarks

Connected to `custom_auth.models.role_merged` in `ShipMonitorConfig.ready`, which `Role.merge_into` sends before the
role is deleted, so the rows do not go with it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `sender` | - | - |
| `source` | - | - |
| `target` | - | - |
| `kwargs` | - | `{}` |

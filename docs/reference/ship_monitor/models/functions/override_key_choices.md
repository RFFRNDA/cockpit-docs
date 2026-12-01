# override_key_choices

Keys of the nodes an override may address, read from `TREE` on demand.

## Definition

- **Type:** Function
- **Namespace:** `ship_monitor.models`

```python
def override_key_choices()
```

## Remarks

A callable so the list follows `TREE` without a migration each time a node
is added. Imported lazily because `landing_nav` imports this module.

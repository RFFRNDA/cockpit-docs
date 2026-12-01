# on_cycle

Codes, sorted, of the roles that reach themselves through `parent`.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def on_cycle()
```

## Remarks

`save` refuses to write a cycle, so these came in around it (an`update`, a bulk write, two saves at the same moment).

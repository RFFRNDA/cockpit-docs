# rewriting

Rewrite several cells of this role and re-derive its holders' columns once, at the end.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def rewriting()
```

## Remarks

Each cell would otherwise walk every holder of the role (and of its
variants) by itself, which is a query or two per person per cell.

# rantai

This role, then its parent, then that one's parent, and so on: most specific first.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def rantai()
```

## Remarks

A cycle (which `save` refuses) ends at the first role met twice, so
a row written around the checks cannot make an access question loop.

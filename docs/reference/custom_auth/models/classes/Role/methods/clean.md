# clean

A role cannot inherit from itself, or from a role below it.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def clean()
```

## Remarks

Depth is not limited: the level of a key always comes from the
nearest role in `rantai()` that has a row for it, so a longer chain
names no more sources than a short one.

This cannot be a `CheckConstraint`: it reads other rows (the parent's
own parent, and so on), which a CHECK in Postgres may not. `save`
calls it too, so a role written outside a form is held to it.

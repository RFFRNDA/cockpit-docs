# held_role_chain

Subquery of the ids of the roles this person holds and every role above them, at any depth.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def held_role_chain()
```

## Remarks

What `can()` reads, and what a page that follows a person's roles reads (the landing's Quick Access
band, `ship_monitor.models.QuickAccessPin`), so a variant of a role answers as its parent does.

UNION, not UNION ALL, drops an id met twice, so a parent cycle written around the checks
ends the walk where `rantai` ends it.

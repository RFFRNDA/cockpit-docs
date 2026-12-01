# has_perm

Django's `app.verb_model` permission; for the wildcard holder it is answered by `can()`.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def has_perm(perm, obj=None)
```

## Remarks

Holding the wildcard row used to mean `is_superuser`, which answers
every permission before asking anything. Now the verb is asked of the
app's own key, so a deny written on a module narrows the wildcard in
Django's admin the way it does on every other screen.

A codename that is not one of the four standard verbs asks for every
write, the strictest answer.

Everyone else keeps Django's own answer (the permissions set on the
account, which no screen here edits), except that a stale`is_superuser` column must not stand in for a wildcard that is gone.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `perm` | - | - |
| `obj` | - | `None` |

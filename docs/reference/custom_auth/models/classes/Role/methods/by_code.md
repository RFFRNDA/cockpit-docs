# by_code

The role with this `code`, born from the env entry, or from `entries[code]`, when its row is not there yet.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def by_code(code, entries=None)
```

## Remarks

What a role is born with is only what is written for it, so a mistyped
code fails here instead of issuing an empty role named after the typo.`entries` is what a caller that makes its own roles (a demo seed) writes
for them; an entry of the env under the same code wins, and a parent is
made first. In a database that is in use the second branch never runs:
the row exists since `ensure_roles`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `code` | - | - |
| `entries` | - | `None` |

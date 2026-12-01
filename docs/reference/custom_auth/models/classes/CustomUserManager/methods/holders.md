# holders

Active people who can do `action` at `key` through its URLs, one at a time.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUserManager`

```python
def holders(key, action=ACTION_VIEW, wildcard=True)
```

## Remarks

A scope is reached only through its module, so a person counts only
when the module opens as well as the scope: the same two questions`AppAccessMiddleware` asks in the same order. A grant on a scope
whose module is shut would otherwise be counted as someone who can
use it, and is not.

A generator, so asking "is there anyone" stops at the first. It asks
each person `can()` rather than re-deriving the answer from rows: the
list can then never disagree with what is enforced.
`wildcard=False` leaves out whoever holds `key` only through `*`
(`CustomUser.is_given`). That is the list for who takes part in
something, as opposed to who may act: full access lets a person step
in, but it should not give them a column on every payment batch.

Only people with a row that names one of the keys asked are looked at:
nobody else can get a yes, and asking every account one by one cost a
query each on a page that lists the holders.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `key` | - | - |
| `action` | - | `ACTION_VIEW` |
| `wildcard` | - | `True` |

# preload_access

Read what `can()` needs about all of `people` in four queries, not one UNION for each of them.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUserManager`

```python
def preload_access(people)
```

## Remarks

Fills the same two caches `CustomUser._load_access` fills for one person, from the same rows, so a
person read here answers exactly as one read alone. A list that asks `can()` or `role_label` of many
people (the holders of a scope, the choices of the persona switch) calls this first. A person whose
access was already read is left as it is; the instances live as long as the request that made them.

Rows become the caches in `_grants_by_key` and `_role_shells`, shared with `_load_access`.

The grants and the roles held come per person; the roles themselves are one small table, read whole,
and the rows are read only for the roles any of them holds and the ones above (walked with `Role.rantai`,
in Python). The Role table is read whole, so that read grows with the roles, not with the people.

### DEBT: `_load_access` still fetches one person's rows in one UNION, where this takes four queries for
### one person or many. Whether this path alone is cheap enough for a single person (four round trips
### against one) needs measuring on Postgres, which this VM cannot reach. Measured there, `_load_access`
### calls this with one person and its UNION goes.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `people` | - | - |

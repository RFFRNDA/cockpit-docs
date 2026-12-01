# merge_into

Give `target` this role's holders and the levels it opens that `target` does not, then delete this role.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def merge_into(target)
```

## Remarks

The wider level wins, key by key. A key where `target` has a deny of
its own is left alone, since a deny is not outvoted. Returns`(carried, skipped)`: the `{key: level}` written to `target`, and the
keys left alone for that reason.

ponytail: levels are carried, not rows, so a deny that only this role
holds is dropped with it. Copy the rows if such a role is ever merged.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `target` | - | - |

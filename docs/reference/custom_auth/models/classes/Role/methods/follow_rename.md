# follow_rename

Move the role `old_code` to the code `RENAMED_ROLES` gives it, or fold it into the role that has it.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def follow_rename(old_code, rename=None)
```

## Remarks

`rename` is `(new code, old label)` for a code that is not in `RENAMED_ROLES`, such as
a panel-made code with a hyphen. Returns `RENAMED`, `MERGED`, `KEPT`, or None when no
such role exists. It never raises over the data it finds: a deploy step must not fail
on what people hold.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `old_code` | - | - |
| `rename` | - | `None` |

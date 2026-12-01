# split_key

('pinishi', 'issues') for 'pinishi.issues', ('pinishi', '') for 'pinishi': a key as its two columns.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def split_key(key)
```

## Remarks

The one place a key is cut. A permission row stores the two parts in`PermissionLine.app` and `.scope`; code names a key as one string
(`can('pinishi.issues')`, a `Scope`), and every reader that needs its
module asks here.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `key` | - | - |

# NavNodeOverride

One admin adjustment to one static node or group of `landing_nav.TREE`.

## Definition

- **Type:** Class
- **Namespace:** `ship_monitor.models`
- **Bases:** `models.Model`

```python
class NavNodeOverride
```

## Remarks

Every field left blank keeps the value written in `TREE`, so a row only
stores what the admin actually changed. A key that later disappears from`TREE` is ignored at render time rather than raising.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [desc](attributes/desc.md) | - |
| [hidden](attributes/hidden.md) | - |
| [key](attributes/key.md) | - |
| [position](attributes/position.md) | - |
| [title](attributes/title.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

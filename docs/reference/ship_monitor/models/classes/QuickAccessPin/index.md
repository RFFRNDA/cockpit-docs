# QuickAccessPin

One node of `landing_nav.TREE` offered in the "Quick Access" band to everyone who holds one role, at an order.

## Definition

- **Type:** Class
- **Namespace:** `ship_monitor.models`
- **Bases:** `models.Model`

```python
class QuickAccessPin
```

## Remarks

The band shows a person's most visited pages first (`PageVisit`); pins fill what is left, so a new account or one
with few visits still gets a band. A person sees the pins of every role they hold and of the roles above them, as`can()` reads them: a node pinned twice shows once, at the lower order. A key that later disappears from `TREE` is
ignored at render time rather than raising, as for `NavNodeOverride`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [key](attributes/key.md) | - |
| [position](attributes/position.md) | - |
| [role](attributes/role.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

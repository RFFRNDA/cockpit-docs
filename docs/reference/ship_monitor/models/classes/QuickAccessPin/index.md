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
| [key](attributes/key.md) | Kunci node statis berhalaman dari landing_nav.TREE yang disematkan pada band Quick Access. |
| [position](attributes/position.md) | Urutan tampilan pin di dalam band Quick Access dengan 0 sebagai posisi pertama. |
| [role](attributes/role.md) | Relasi ForeignKey ke custom_auth.Role yang berhak melihat pin Quick Access ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model QuickAccessPin berupa verbose_name dan unique constraint (role, key). |

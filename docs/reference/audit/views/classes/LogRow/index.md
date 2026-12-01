# LogRow

Satu baris log yang sudah siap dicetak.

## Definition

- **Type:** Class
- **Namespace:** `audit.views`
- **Bases:** `NamedTuple`

```python
class LogRow
```

## Remarks

Template tidak bisa membandingkan `action` sebuah baris dengan
``LogEntry.Action.ACCESS`` -- bahasa templatenya sengaja tidak punya
konstanta -- jadi bedanya diputuskan di sini dan yang menyeberang cuma
hasilnya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [access_query](attributes/access_query.md) | - |
| [action_slug](attributes/action_slug.md) | - |
| [changes](attributes/changes.md) | - |
| [entry](attributes/entry.md) | - |
| [is_system](attributes/is_system.md) | - |
| [notes](attributes/notes.md) | - |
| [who](attributes/who.md) | - |

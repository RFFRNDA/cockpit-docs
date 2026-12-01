# CardEvent

One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of them filters on `kind=MOVED`.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class CardEvent
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actor](attributes/actor.md) | - |
| [at](attributes/at.md) | - |
| [issue](attributes/issue.md) | - |
| [kind](attributes/kind.md) | - |
| [note](attributes/note.md) | - |
| [owner](attributes/owner.md) | - |
| [to_category](attributes/to_category.md) | - |
| [to_column_name](attributes/to_column_name.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | - |
| `Meta` | - |

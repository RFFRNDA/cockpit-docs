# Board

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class Board
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | - |
| [issue_counter](attributes/issue_counter.md) | - |
| [key](attributes/key.md) | - |
| [name](attributes/name.md) | - |
| [updated_at](attributes/updated_at.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [add_default_columns](methods/add_default_columns.md) | - |
| [column_to_hand_over](methods/column_to_hand_over.md) | A column of this board that stays, for the cards of the columns in `going` (their pks). |
| [ensure_columns](methods/ensure_columns.md) | The columns of the board, giving a board that has none the five a new board starts with. |
| [first_column](methods/first_column.md) | - |
| [next_number](methods/next_number.md) | The next card number of this board; the board row is locked so two cards never share one. |
| [people](methods/people.md) | Users offered for `role`: the ones picked on this board, or every active user while none is picked. |
| [prefix_for](methods/prefix_for.md) | The prefix a project name suggests: the initials of its words, or the first three letters of one word. |

# BodComment

A BoD comment on exactly one issue or one request (CHECK below).

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class BodComment
```

## Remarks

Both parents CASCADE, so a comment loses its parent only by being written
without one; the comment form refuses that, and 0017 removed the rows
that already had none or two.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bod_request](attributes/bod_request.md) | - |
| [comment](attributes/comment.md) | - |
| [created_at](attributes/created_at.md) | - |
| [obstacle](attributes/obstacle.md) | - |
| [project_id](attributes/project_id.md) | Project tempat komentar ini tampil, dibaca dari induknya. |
| [updated_at](attributes/updated_at.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

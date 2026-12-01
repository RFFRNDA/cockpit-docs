# BodComment

A BoD comment on a request to the BoD.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class BodComment
```

## Remarks

BoD comments on an issue are `ObstacleComment` rows on the BoD channel
(0012 moved them there): one table per thing commented on, so no row can
point at two parents or none.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bod_request](attributes/bod_request.md) | - |
| [comment](attributes/comment.md) | - |
| [created_at](attributes/created_at.md) | - |
| [project_id](attributes/project_id.md) | - |
| [updated_at](attributes/updated_at.md) | - |

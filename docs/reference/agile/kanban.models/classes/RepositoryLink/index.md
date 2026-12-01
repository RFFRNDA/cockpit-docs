# RepositoryLink

A code repository whose issues and merge requests feed one board.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class RepositoryLink
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [board](attributes/board.md) | Relasi ke Board Kanban yang terhubung dengan repositori ini. |
| [host](attributes/host.md) | URL dasar host GitLab repositori. |
| [path](attributes/path.md) | Path grup dan nama repositori seperti team/app. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk pengurutan path serta unique constraint kombinasi host dan path. |

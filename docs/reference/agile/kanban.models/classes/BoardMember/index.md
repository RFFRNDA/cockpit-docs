# BoardMember

A person a board offers when a card is given a reporter or an assignee.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class BoardMember
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [board](attributes/board.md) | Relasi ke Board tempat pengguna didaftarkan sebagai anggota. |
| [role](attributes/role.md) | Peran anggota pada papan berdasarkan pilihan Role yaitu reporter atau assignee. |
| [user](attributes/user.md) | Relasi ke pengguna yang menjadi anggota papan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk menjaga keunikan kombinasi board, user, dan role. |
| `Role` | Pilihan peran anggota papan yaitu Reporter dan Assignee. |

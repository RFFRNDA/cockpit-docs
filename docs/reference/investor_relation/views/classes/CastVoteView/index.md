# CastVoteView

Record the signed-in user's vote; the unique constraint on Vote refuses a second one.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.views`
- **Bases:** `View`

```python
class CastVoteView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi pilihan suara dan status login pengguna, lalu menyimpan Vote secara atomik sambil menolak duplikasi suara per proposal melalui UniqueConstraint. |

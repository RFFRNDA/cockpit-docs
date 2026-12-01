# AuthorOrModerator

A comment's author edits and deletes it; so does whoever may delete on this tab.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `AuthorOnly`

```python
class AuthorOrModerator
```

## Remarks

The delete permission of the route's scope is the moderator's mark, as it
was before comments carried an author: the address then let any writer of
the module through, and the issue tracker drew delete for `can_delete`.

## Methods

| Method | Description |
| :--- | :--- |
| [moderates](methods/moderates.md) | Mengembalikan kebenaran apakah `user` memiliki izin hapus pada scope rute komentar yang sedang diakses. |

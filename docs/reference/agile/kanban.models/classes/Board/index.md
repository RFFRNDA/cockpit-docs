# Board

Model papan proyek Kanban yang menyimpan kunci awalan nomor card dan penghitung nomor urut.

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
| [created_at](attributes/created_at.md) | Waktu pembuatan papan yang diisi otomatis saat dibuat. |
| [issue_counter](attributes/issue_counter.md) | Nomor urut terakhir yang pernah diberikan ke card pada papan ini dan tidak dapat disunting langsung. |
| [key](attributes/key.md) | Kode unik awalan nomor card pada papan, misalnya PAL untuk PAL-1. |
| [name](attributes/name.md) | Nama papan atau proyek Kanban. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir papan yang diperbarui otomatis saat disimpan. |

## Methods

| Method | Description |
| :--- | :--- |
| [add_default_columns](methods/add_default_columns.md) | Membuat lima kolom bawaan dari DEFAULT_COLUMNS pada papan secara bulk setelah posisi kolom terakhir. |
| [column_to_hand_over](methods/column_to_hand_over.md) | A column of this board that stays, for the cards of the columns in `going` (their pks). |
| [ensure_columns](methods/ensure_columns.md) | The columns of the board, giving a board that has none the five a new board starts with. |
| [first_column](methods/first_column.md) | Mengembalikan kolom pertama pada papan setelah memastikan kolom bawaan tersedia. |
| [next_number](methods/next_number.md) | The next card number of this board; the board row is locked so two cards never share one. |
| [people](methods/people.md) | Users offered for `role`: the ones picked on this board, or every active user while none is picked. |
| [prefix_for](methods/prefix_for.md) | The prefix a project name suggests: the initials of its words, or the first three letters of one word. |

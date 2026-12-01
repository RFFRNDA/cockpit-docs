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
| [actor](attributes/actor.md) | Relasi opsional ke pengguna yang melakukan aksi pada card. |
| [at](attributes/at.md) | Waktu terjadinya peristiwa card yang diisi otomatis saat dibuat. |
| [issue](attributes/issue.md) | Relasi ke Issue Kanban yang memiliki riwayat peristiwa ini. |
| [kind](attributes/kind.md) | Jenis peristiwa card berdasarkan pilihan Kind yaitu created, moved, atau noted. |
| [note](attributes/note.md) | Isi catatan pada peristiwa bertipe noted yang dibiarkan kosong untuk pembuatan atau pemindahan card. |
| [owner](attributes/owner.md) | Relasi ke pengguna assignee card pada saat peristiwa terjadi. |
| [to_category](attributes/to_category.md) | Kategori kolom tujuan saat peristiwa dicatat berdasarkan Column.Category. |
| [to_column_name](attributes/to_column_name.md) | Nama kolom pada saat peristiwa dicatat. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | Pilihan jenis peristiwa riwayat card yaitu Created, Moved, dan Noted. |
| `Meta` | Konfigurasi metadata model untuk pengurutan terbaru serta indeks pada to_category dan at. |

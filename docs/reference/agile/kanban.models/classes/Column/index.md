# Column

Model kolom pada papan Kanban yang mengelompokkan card menurut posisi dan kategori status.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class Column
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [board](attributes/board.md) | Relasi ke Board pemilik kolom. |
| [category](attributes/category.md) | Kategori alur kerja kolom berdasarkan Column.Category dengan bawaan TODO. |
| [name](attributes/name.md) | Nama tampilan kolom pada papan Kanban. |
| [position](attributes/position.md) | Urutan posisi kolom di dalam papan dengan nilai bawaan 0. |
| [wip_limit](attributes/wip_limit.md) | Batas jumlah maksimal card dalam kolom yang bersifat opsional. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Category` | Pilihan kategori status kolom yaitu To do, In progress, dan Done. |
| `Meta` | Konfigurasi metadata model untuk mengurutkan kolom berdasarkan board_id, position, dan id. |

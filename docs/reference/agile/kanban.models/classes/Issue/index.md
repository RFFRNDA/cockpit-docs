# Issue

Model card pada papan Kanban yang menyimpan nomor urut per papan, kolom, prioritas, penugasan, tenggat, dan riwayat perpindahan.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class Issue(*args, **kwargs)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [assignee](attributes/assignee.md) | Relasi ke pengguna yang ditugaskan mengerjakan card. |
| [board](attributes/board.md) | Relasi ke Board Kanban pemilik card. |
| [column](attributes/column.md) | Relasi ke Column tempat card berada dengan perilaku pemindahan card ke kolom lain saat kolom dihapus. |
| [created_at](attributes/created_at.md) | Waktu pembuatan card yang diisi otomatis saat dibuat. |
| [description](attributes/description.md) | Deskripsi rinci pekerjaan pada card yang bersifat opsional. |
| [due_date](attributes/due_date.md) | Tanggal target penyelesaian card yang bersifat opsional. |
| [due_note](attributes/due_note.md) | Properti yang mengembalikan teks keterangan kedekatan tenggat waktu card. |
| [is_done](attributes/is_done.md) | Properti boolean yang bernilai True jika kategori kolom card saat ini adalah DONE. |
| [issue_type](attributes/issue_type.md) | Jenis card berdasarkan Issue.Type dengan bawaan Task. |
| [key](attributes/key.md) | Properti yang memformat kode pengenal card dari key papan dan nomor card. |
| [labels](attributes/labels.md) | Relasi many-to-many ke Label yang terpasang pada card. |
| [number](attributes/number.md) | Nomor urut card yang unik per papan dan diisi otomatis saat pertama kali disimpan. |
| [priority](attributes/priority.md) | Tingkat prioritas card berdasarkan Issue.Priority dengan bawaan Medium. |
| [rank](attributes/rank.md) | Posisi urutan card di dalam kolomnya. |
| [reporter](attributes/reporter.md) | Relasi ke pengguna yang melaporkan atau membuat card. |
| [title](attributes/title.md) | Judul ringkas card Kanban. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir card yang diperbarui otomatis saat disimpan. |
| [urgency](attributes/urgency.md) | How close the target date is: done, overdue, today, soon (up to 3 days), week, later or none. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi bahwa kolom yang dipilih berada pada papan yang sama dengan board milik card. |
| [save](methods/save.md) | Mengisi kolom awal dan nomor card saat pembuatan baru lalu mencatat CardEvent pembuatan atau perpindahan kolom. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk urutan kolom-rank-id serta unique constraint nomor card per papan. |
| `Priority` | Pilihan prioritas card yaitu Low, Medium, High, dan Urgent. |
| `Type` | Pilihan jenis card Kanban yaitu Task, Bug, dan Story. |

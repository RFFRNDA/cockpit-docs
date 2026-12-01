# Attributes (Issue)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [assignee](assignee.md) | - | Relasi ke pengguna yang ditugaskan mengerjakan card. |
| [board](board.md) | - | Relasi ke Board Kanban pemilik card. |
| [column](column.md) | - | Relasi ke Column tempat card berada dengan perilaku pemindahan card ke kolom lain saat kolom dihapus. |
| [created_at](created_at.md) | - | Waktu pembuatan card yang diisi otomatis saat dibuat. |
| [description](description.md) | - | Deskripsi rinci pekerjaan pada card yang bersifat opsional. |
| [due_date](due_date.md) | - | Tanggal target penyelesaian card yang bersifat opsional. |
| [due_note](due_note.md) | - | Properti yang mengembalikan teks keterangan kedekatan tenggat waktu card. |
| [is_done](is_done.md) | - | Properti boolean yang bernilai True jika kategori kolom card saat ini adalah DONE. |
| [issue_type](issue_type.md) | - | Jenis card berdasarkan Issue.Type dengan bawaan Task. |
| [key](key.md) | - | Properti yang memformat kode pengenal card dari key papan dan nomor card. |
| [labels](labels.md) | - | Relasi many-to-many ke Label yang terpasang pada card. |
| [number](number.md) | - | Nomor urut card yang unik per papan dan diisi otomatis saat pertama kali disimpan. |
| [priority](priority.md) | - | Tingkat prioritas card berdasarkan Issue.Priority dengan bawaan Medium. |
| [rank](rank.md) | - | Posisi urutan card di dalam kolomnya. |
| [reporter](reporter.md) | - | Relasi ke pengguna yang melaporkan atau membuat card. |
| [title](title.md) | - | Judul ringkas card Kanban. |
| [updated_at](updated_at.md) | - | Waktu pembaruan terakhir card yang diperbarui otomatis saat disimpan. |
| [urgency](urgency.md) | - | How close the target date is: done, overdue, today, soon (up to 3 days), week, later or none. |

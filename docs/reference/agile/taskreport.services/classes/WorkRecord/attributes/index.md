# Attributes (WorkRecord)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [done](done.md) | `bool` | Penanda boolean apakah item pekerjaan sudah berstatus selesai. |
| [done_at](done_at.md) | `datetime \| None` | Waktu item selesai berdasarkan auditlog atau CardEvent, atau fallback updated_at. |
| [estimated](estimated.md) | `bool` | Penanda boolean bahwa waktu selesai merupakan perkiraan dari updated_at karena tidak ada catatan log. |
| [group](group.md) | `str` | Nama project Scrum atau nama papan Kanban tempat item berada. |
| [key](key.md) | `str` | Kode atau representasi pengenal item pekerjaan. |
| [kind](kind.md) | `str` | Jenis item pekerjaan yaitu story, task, atau bug. |
| [level](level.md) | `str` | Tingkat keparahan bug pada Scrum atau prioritas card pada Kanban. |
| [opened_at](opened_at.md) | `datetime` | Waktu item pekerjaan pertama kali dibuat. |
| [person](person.md) | `object` | Objek User pemilik atau penanggung jawab pekerjaan, atau None. |
| [source](source.md) | `str` | Sumber data pekerjaan yaitu 'scrum' atau 'kanban'. |
| [title](title.md) | `str` | Judul item pekerjaan. |

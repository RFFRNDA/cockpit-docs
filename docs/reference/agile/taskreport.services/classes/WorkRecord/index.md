# WorkRecord

Dataclass frozen yang menyatukan representasi satu item pekerjaan dari Scrum maupun Kanban untuk perhitungan laporan.

## Definition

- **Type:** Class
- **Namespace:** `agile.taskreport.services`

```python
class WorkRecord(source: str, kind: str, key: str, title: str, person: object, level: str, group: str, done: bool, opened_at: datetime, done_at: datetime | None, estimated: bool)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [done](attributes/done.md) | Penanda boolean apakah item pekerjaan sudah berstatus selesai. |
| [done_at](attributes/done_at.md) | Waktu item selesai berdasarkan auditlog atau CardEvent, atau fallback updated_at. |
| [estimated](attributes/estimated.md) | Penanda boolean bahwa waktu selesai merupakan perkiraan dari updated_at karena tidak ada catatan log. |
| [group](attributes/group.md) | Nama project Scrum atau nama papan Kanban tempat item berada. |
| [key](attributes/key.md) | Kode atau representasi pengenal item pekerjaan. |
| [kind](attributes/kind.md) | Jenis item pekerjaan yaitu story, task, atau bug. |
| [level](attributes/level.md) | Tingkat keparahan bug pada Scrum atau prioritas card pada Kanban. |
| [opened_at](attributes/opened_at.md) | Waktu item pekerjaan pertama kali dibuat. |
| [person](attributes/person.md) | Objek User pemilik atau penanggung jawab pekerjaan, atau None. |
| [source](attributes/source.md) | Sumber data pekerjaan yaitu 'scrum' atau 'kanban'. |
| [title](attributes/title.md) | Judul item pekerjaan. |

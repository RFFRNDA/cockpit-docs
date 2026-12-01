# MilestoneProcess

One step of a milestone's own process, shown in the Milestones tab.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class MilestoneProcess
```

## Remarks

Steps are data, not code: every milestone (a `TaskRegister` marked`is_milestone`) carries its own list, and two milestones need not share a
single step name or count. The columns follow the checkpoint sheets kept
per milestone (No, Dokumen, PIC, Proses Approval, Checklist, Keterangan).

Status is stored, not derived from dates: it is a checklist call made by a
person, and those sheets carry no dates to derive it from. A sheet column
with no field here lands in `extra` as label -> value, so a milestone that
tracks something else still shows it without a migration. Details and
approval steps are `MilestoneProcessItem` rows, edited in place on the tab.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approval_items](attributes/approval_items.md) | Properti yang memfilter daftar `MilestoneProcessItem` berjenis `APPROVAL` dari `items.all()`. |
| [completed_on](attributes/completed_on.md) | Tanggal selesai aktual langkah milestone yang otomatis diisi atau dikosongkan mengikuti `status`. |
| [detail_items](attributes/detail_items.md) | Properti yang memfilter daftar `MilestoneProcessItem` berjenis `DETAIL` dari `items.all()`. |
| [due_date](attributes/due_date.md) | Tanggal target penyelesaian langkah milestone (`Target`). |
| [extra](attributes/extra.md) | Field JSON untuk menyimpan kolom tambahan (`label -> value`) dari lembar checkpoint impor. |
| [milestone](attributes/milestone.md) | FK ke baris milestone `TaskRegister` pemilik langkah proses ini. |
| [name](attributes/name.md) | Nama langkah proses atau dokumen pada milestone (`Process / dokumen`). |
| [notes](attributes/notes.md) | Keterangan tambahan mengenai langkah milestone. |
| [pic](attributes/pic.md) | Penanggung jawab (`PIC`) langkah milestone. |
| [seq](attributes/seq.md) | Nomor urut langkah proses pada milestone. |
| [status](attributes/status.md) | Status langkah milestone berdasarkan `MilestoneProcess.Status` dengan bawaan `NOT_STARTED`. |
| [status_note](attributes/status_note.md) | Catatan keterangan status langkah milestone. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Menyelaraskan `completed_on` dan memastikan proses hanya menempel pada `TaskRegister` yang bertanda `is_milestone`. |
| [save](methods/save.md) | Menyelaraskan `completed_on` dengan `status` lalu menyimpan baris ke database. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan proses menurut `seq` lalu `pk` serta menjaga `completed_on` hanya terisi saat status `done`. |
| `Status` | Pilihan `TextChoices` status pengerjaan langkah milestone (`Belum mulai`, `Berjalan`, `Selesai`). |

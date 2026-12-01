# Attributes (MilestoneProcess)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approval_items](approval_items.md) | - | Properti yang memfilter daftar `MilestoneProcessItem` berjenis `APPROVAL` dari `items.all()`. |
| [completed_on](completed_on.md) | - | Tanggal selesai aktual langkah milestone yang otomatis diisi atau dikosongkan mengikuti `status`. |
| [detail_items](detail_items.md) | - | Properti yang memfilter daftar `MilestoneProcessItem` berjenis `DETAIL` dari `items.all()`. |
| [due_date](due_date.md) | - | Tanggal target penyelesaian langkah milestone (`Target`). |
| [extra](extra.md) | - | Field JSON untuk menyimpan kolom tambahan (`label -> value`) dari lembar checkpoint impor. |
| [milestone](milestone.md) | - | FK ke baris milestone `TaskRegister` pemilik langkah proses ini. |
| [name](name.md) | - | Nama langkah proses atau dokumen pada milestone (`Process / dokumen`). |
| [notes](notes.md) | - | Keterangan tambahan mengenai langkah milestone. |
| [pic](pic.md) | - | Penanggung jawab (`PIC`) langkah milestone. |
| [seq](seq.md) | - | Nomor urut langkah proses pada milestone. |
| [status](status.md) | - | Status langkah milestone berdasarkan `MilestoneProcess.Status` dengan bawaan `NOT_STARTED`. |
| [status_note](status_note.md) | - | Catatan keterangan status langkah milestone. |

# Attributes (ProcessStage)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [completed_date](completed_date.md) | - | Tanggal diselesaikannya tahapan proses ini secara opsional. |
| [element](element.md) | - | FK ke `ShipElement` pemilik tahapan proses. |
| [last_updated](last_updated.md) | - | Tanggal pembaruan terakhir tahapan yang diisi otomatis saat disimpan. |
| [notes](notes.md) | - | Catatan tambahan mengenai pelaksanaan tahapan proses. |
| [stage_name](stage_name.md) | - | Nama tahapan proses milik elemen. |
| [status](status.md) | - | Status tahapan berdasarkan `ProcessStage.StatusChoices` dengan bawaan `PENDING`. |

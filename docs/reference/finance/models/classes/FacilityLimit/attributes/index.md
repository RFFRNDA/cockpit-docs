# Attributes (FacilityLimit)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | DecimalField batas maksimum penarikan fasilitas dalam mata uang fasilitas (`>= 0`). |
| [date](date.md) | - | DateField tanggal mulai berlakunya catatan batas fasilitas ini. |
| [entered_at](entered_at.md) | - | DateTimeField (`auto_now_add=True`) waktu pencatatan batas fasilitas. |
| [entered_by](entered_by.md) | - | ForeignKey opsional (`SET_NULL`, non-editable) ke model user pencatat batas fasilitas. |
| [facility](facility.md) | - | ForeignKey (`PROTECT`) ke `Facility` pemilik batas kredit ini. |
| [Restoration](Restoration.md) | - | Referensi kelas pilihan `Restoration` pada `FacilityLimit` untuk aturan pemulihan limit. |
| [restoration](restoration_2.md) | - | CharField opsional pilihan `Restoration` yang menentukan kapan limit terpakai kembali tersedia. |
| [writer](writer.md) | - | Who wrote it, as a name; empty once that account is gone. |

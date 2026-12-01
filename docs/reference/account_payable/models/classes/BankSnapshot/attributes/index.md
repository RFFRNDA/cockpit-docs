# Attributes (BankSnapshot)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [as_of](as_of.md) | - | Tanggal posisi berlakunya data laporan bank pada snapshot ini. |
| [entered_at](entered_at.md) | - | Timestamp saat baris snapshot bank ini dicatat ke sistem. |
| [entered_by](entered_by.md) | - | Relasi opsional ke akun pengguna yang mengunggah atau memasukkan snapshot bank ini. |
| [facility](facility.md) | - | Relasi opsional ke `finance.Facility` pemilik snapshot, atau null jika pengunggah tidak mengisinya. |
| [facility_label](facility_label.md) | - | The facility's label (name and currency), or the words for a list written by someone who did not give one. |
| [KIND](KIND.md) | - | Nama jenis daftar bank yang diisi oleh subclass untuk format tampilan `__str__`. |
| [writer](writer.md) | - | Who wrote it, as a name; empty once that account is gone. |

# Attributes (ClickHouseColumnProfile)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [column](column.md) | - | Relasi OneToOneField ke model ClickHouseColumn pemilik profil statistik dengan penghapusan cascade. |
| [refreshed_at](refreshed_at.md) | - | Waktu pembaruan terakhir profil kolom yang diperbarui otomatis setiap kali disimpan. |
| [stats](stats.md) | - | Field JSON dengan default dict untuk menyimpan statistik profiling per kolom ClickHouse. |

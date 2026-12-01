# Attributes (Token)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Waktu pembuatan record Token yang diisi otomatis saat baris pertama kali dibuat. |
| [is_active](is_active.md) | - | Penanda boolean status aktif Token dengan nilai default True. |
| [service_name](service_name.md) | - | Nama layanan eksternal terkait Token sepanjang maksimal 100 karakter. |
| [token_value](token_value.md) | - | Nilai Token API sepanjang maksimal 500 karakter. |
| [updated_at](updated_at.md) | - | Waktu pembaruan terakhir record Token yang diperbarui otomatis setiap kali disimpan. |
| [user](user.md) | - | Relasi ForeignKey ke user pemilik Token dengan penghapusan cascade. |

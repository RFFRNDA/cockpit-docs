# Attributes (PermissionGrant)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [audit_prefetch](audit_prefetch.md) | - | Tuple relasi ('user',) yang di-prefetch sebelum penghapusan grant agar __str__ tetap terbaca saat pencatatan audit. |
| [expires_at](expires_at.md) | - | Waktu kedaluwarsa grant akses sementara, atau None jika grant berlaku seterusnya. |
| [granted_at](granted_at.md) | - | Timestamp otomatis saat baris PermissionGrant pertama kali dibuat. |
| [granted_by](granted_by.md) | - | Relasi ForeignKey ke akun administrator yang memberikan atau mencatat baris grant ini. |
| [objects](objects.md) | - | Manager default PermissionGrant yang dibangun dari PermissionGrantQuerySet. |
| [reason](reason.md) | - | Catatan alasan pemberian atau pencabutan akses per pengguna untuk keperluan peninjauan. |
| [user](user.md) | - | Relasi ForeignKey ke pengguna penerima pemberian atau pencabutan akses. |

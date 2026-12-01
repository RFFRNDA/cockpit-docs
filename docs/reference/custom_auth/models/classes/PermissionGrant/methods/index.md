# Methods (PermissionGrant)

| Method | Description |
| :--- | :--- |
| [delete](delete.md) | Menghapus baris PermissionGrant lalu menyegarkan cache akses dan flag admin milik user melalui _segarkan_penerima. |
| [masih_berlaku](masih_berlaku.md) | Belum lewat `expires_at`. Grant tanpa masa berlaku selalu True. Pasangan Python dari `PermissionGrantQuerySet.live`. |
| [save](save.md) | Menyimpan baris PermissionGrant lalu menyegarkan cache akses dan flag admin milik user melalui _segarkan_penerima. |

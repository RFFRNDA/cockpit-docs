# PermissionGrant

Satu baris = satu pemberian atau pencabutan akses untuk satu orang.

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `PermissionLine`

```python
class PermissionGrant
```

## Remarks

Lapisan paling atas: role menentukan jatah bawaan, baris di sini yang
menimpanya per user. Itu yang menutup alasan terbesar orang dijadikan
pemegang akses penuh selama ini -- butuh satu modul di luar jatah rolenya,
dan satu-satunya pilihan yang ada adalah memberi segalanya.

Baris kembar sengaja **tidak** dilarang lewat unique constraint. Pemberian
yang sama bisa terjadi dua kali dengan pemberi dan alasan yang berbeda, dan
riwayat itu justru yang ingin disimpan; resolusinya sendiri tidak
terganggu, karena `deny` selalu menang dan dari `allow` yang diambil selalu
yang paling luas.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [audit_prefetch](attributes/audit_prefetch.md) | Tuple relasi ('user',) yang di-prefetch sebelum penghapusan grant agar __str__ tetap terbaca saat pencatatan audit. |
| [expires_at](attributes/expires_at.md) | Waktu kedaluwarsa grant akses sementara, atau None jika grant berlaku seterusnya. |
| [granted_at](attributes/granted_at.md) | Timestamp otomatis saat baris PermissionGrant pertama kali dibuat. |
| [granted_by](attributes/granted_by.md) | Relasi ForeignKey ke akun administrator yang memberikan atau mencatat baris grant ini. |
| [objects](attributes/objects.md) | Manager default PermissionGrant yang dibangun dari PermissionGrantQuerySet. |
| [reason](attributes/reason.md) | Catatan alasan pemberian atau pencabutan akses per pengguna untuk keperluan peninjauan. |
| [user](attributes/user.md) | Relasi ForeignKey ke pengguna penerima pemberian atau pencabutan akses. |

## Methods

| Method | Description |
| :--- | :--- |
| [delete](methods/delete.md) | Menghapus baris PermissionGrant lalu menyegarkan cache akses dan flag admin milik user melalui _segarkan_penerima. |
| [masih_berlaku](methods/masih_berlaku.md) | Belum lewat `expires_at`. Grant tanpa masa berlaku selalu True. Pasangan Python dari `PermissionGrantQuerySet.live`. |
| [save](methods/save.md) | Menyimpan baris PermissionGrant lalu menyegarkan cache akses dan flag admin milik user melalui _segarkan_penerima. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model PermissionGrant berupa pengurutan '-granted_at' dan constraint agar app tidak mengandung titik. |

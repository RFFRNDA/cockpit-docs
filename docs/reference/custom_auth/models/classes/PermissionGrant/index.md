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
| [audit_prefetch](attributes/audit_prefetch.md) | - |
| [expires_at](attributes/expires_at.md) | - |
| [granted_at](attributes/granted_at.md) | - |
| [granted_by](attributes/granted_by.md) | - |
| [objects](attributes/objects.md) | - |
| [reason](attributes/reason.md) | - |
| [user](attributes/user.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [delete](methods/delete.md) | - |
| [masih_berlaku](methods/masih_berlaku.md) | Belum lewat `expires_at`. Grant tanpa masa berlaku selalu True. Pasangan Python dari `PermissionGrantQuerySet.live`. |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

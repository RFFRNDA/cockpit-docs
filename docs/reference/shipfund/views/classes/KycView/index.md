# KycView

Admin menetapkan status KYC seorang investor.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class KycView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.REVIEW yang membatasi penetapan status KYC investor. |
| [OWN_PROFILE](attributes/OWN_PROFILE.md) | Pesan galat terjemahan yang melarang admin mengubah status verifikasi KYC milik profilnya sendiri. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Mencegah perubahan KYC pada profil akun sendiri, memvalidasi pilihan KYC dan keberadaan dokumen bila TERVERIFIKASI, lalu menyimpan status baru dan mengirim notifikasi. |

# CampaignCancelView

Admin membatalkan campaign, dan dana investornya diinstruksikan pulang.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class CampaignCancelView
```

## Remarks

Ini ujung ketiga siklus hidup campaign, dan satu-satunya yang mengembalikan
uang. Bentuknya tetap jalur dua langkah yang sama dengan pencairan dan
pembayaran: yang terbit di sini instruksi per penempatan, dan tiap order
baru berstatus DIKEMBALIKAN saat kustodian mengabarkan eksekusinya.

**Campaign-nya sendiri berpindah ke BATAL sekarang juga, tidak menunggu
kustodian.** Keduanya keputusan yang berbeda pemiliknya: membatalkan
penawaran keputusan PT PAL, memindahkan uang keputusan kustodian. Menunda
status batalnya sampai seluruh refund mendarat berarti campaign yang sudah
dibatalkan tetap menerima penempatan dana baru selama refund itu berjalan --
dan yang menutup pintu itu justru status ini.

Scope meja review saja, bukan scope Issuer Desk: yang membatalkan bukan
yang menerbitkan, dengan alasan yang sama yang membuat penerbitan campaign
lewat meja review.

Alasannya wajib, dan tercatat di `catatan_review` berikut siapa yang
memutuskannya dan kapan -- jejak yang sama yang dipakai persetujuan dan
penolakan campaign. Alasan itu yang dibaca investor di kabar pengembalian
dananya dan di halaman campaign-nya sesudahnya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.REVIEW yang membatasi pembatalan campaign hanya kepada peninjau. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi kelayakan pembatalan campaign, kecukupan dana tersedia di escrow, dan alasan pembatalan, lalu menginstruksikan pengembalian dana, mengubah status ke BATAL, dan mengirim notifikasi. |

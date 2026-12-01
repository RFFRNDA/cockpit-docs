# FundEscrowView

Mengumumkan dana dari PT PAL yang akan mengisi rekening escrow campaign.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class FundEscrowView
```

## Remarks

Peran dan bentuknya sama dengan dua view uang di atasnya: yang terbit
instruksi, dan saldonya baru bergerak saat kustodian mengabarkan uangnya
benar-benar mendarat. Bedanya cuma arah -- di sini uang masuk.

Kenapa jalurnya perlu ada sama sekali: satu-satunya uang yang pernah masuk
ke rekening escrow adalah setoran investor, sementara yang dikembalikan
kepadanya pokok yang sama ditambah imbal hasil. Selisihnya datang dari
hasil kapalnya, di luar aplikasi ini, dan tanpa jalur ini `MarkPaidView` di
atas menolak kewajiban terakhir tiap campaign -- dengan benar, karena
saldonya memang tidak cukup.

Nominalnya diketik, bukan diturunkan dari kewajiban yang terjadwal. Berapa
yang dikirim keputusan treasury PT PAL: satu transfer boleh menutup
beberapa kewajiban sekaligus, atau baru sebagian. Halaman Issuer Desk
menghitungkan kekurangannya sebagai isian awal, dan itu saran -- bukan
besaran yang dipaksakan.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.ISSUER yang membatasi pengumuman dana masuk dari PT PAL ke rekening escrow. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memeriksa kesiapan rekening escrow, status campaign, dan keabsahan nominal positif sebelum memanggil escrow.instruksikan_pendanaan untuk mengumumkan dana masuk PT PAL. |

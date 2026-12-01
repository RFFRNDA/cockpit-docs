# masih_menunggu_setoran

Setoran untuk order ini masih boleh dibukukan?

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Order`

## Remarks

Bukan `menunggu_dana` saja. Campaign yang sudah dibatalkan tidak punya
tempat untuk uang yang baru mendarat: `dana_terkumpul`-nya sedang
dikembalikan, jadwalnya tidak akan pernah dibayar, dan yang terbit dari
setoran yang lolos ke sana cuma satu order aktif di campaign yang tidak
berjalan lagi. Yang benar dalam keadaan itu bukan membukukannya diam-diam
melainkan menolaknya dengan sebab yang bisa dibaca orang.

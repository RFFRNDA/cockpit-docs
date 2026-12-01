# PlaceFundsView

Investor menempatkan dana di satu campaign.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `View`

```python
class PlaceFundsView
```

## Remarks

Bank asal setorannya ikut diambil di sini, dan bawaannya bank tujuan imbal
hasil investornya: rekening yang menerima imbal hasil dan rekening yang
dipakai menyetor pada umumnya satu.

Bawaannya dipasang **di dua tempat**, dan keduanya perlu. Dropdown di
halaman berdiri dengan bank itu sudah terpilih supaya investor melihat
bawaannya sebelum menekan tombol; kalau POST-nya sampai ke sini tanpa
menyebut bank sama sekali -- form lama yang di-cache, skrip pihak lain, tes
yang cuma mengirim nominal -- bawaan yang sama dipasang di server. Yang
dijaga bentuk itu satu hal: tidak ada jalur yang menghasilkan order tanpa
bank asal padahal investornya punya rekening tujuan.

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi profil investor, nominal positif dan batas tiket/sisa dana, jendela campaign, bank setor, dan kesiapan rekening escrow sebelum membuat Order berstatus MENUNGGU_DANA, menerbitkan VA, dan mengirim notifikasi. |

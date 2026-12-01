# PayoutAccountView

Investor mengisi rekening tujuan imbal hasil dan pokoknya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhInvestor`, `View`

```python
class PayoutAccountView
```

## Remarks

Satu-satunya tempat di modul ini yang menyimpan detail bank milik investor,
dan arahnya cuma keluar: yang disimpan alamat kirim, bukan akses. Tidak ada
satu pun jalur di repo ini yang membaca saldo rekening siapa pun.

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi RekeningTujuanForm milik investor aktif, menyimpan rekening tujuan bila valid, lalu mengarahkan kembali ke halaman portofolio dengan pesan status. |

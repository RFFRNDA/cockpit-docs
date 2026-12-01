# kembali_ke

Alamat tujuan sesudah sebuah POST, hanya kalau ia masih di situs ini.

## Definition

- **Type:** Function
- **Namespace:** `shipfund.views`

```python
def kembali_ke(request, bawaan)
```

## Remarks

`?kembali=` datang dari markup halaman yang mengirim form-nya, tapi yang
sampai ke sini isi request -- dan request bisa disusun siapa saja. Tanpa
saringan ini, satu tautan yang menembak POST ke rute modul ini bisa
memulangkan orangnya ke situs mana pun, lengkap dengan alamat asal yang
terlihat benar di bilah alamat sampai detik terakhir.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `bawaan` | - | - |

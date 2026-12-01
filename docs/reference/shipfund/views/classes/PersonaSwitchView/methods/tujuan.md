# tujuan

Halaman tempat mendarat sesudah persona-nya berganti.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.views`
- **Class:** `PersonaSwitchView`

```python
def tujuan(request)
```

## Remarks

Biasanya halaman yang sedang dibuka. Tapi berpindah sambil berdiri di
halaman yang tidak boleh dilihat persona barunya -- berpindah ke
surveyor dari Issuer Desk, misalnya -- akan mendarat di 403, dan halaman 403
proyek ini tidak memuat header ShipFund: pemilih personanya ikut hilang,
jadi satu klik yang wajar berakhir di jalan buntu yang cuma bisa
dibatalkan tombol back.

Karena itu tujuannya diperiksa lebih dulu. Yang tidak boleh dibuka
dialihkan ke katalog -- satu-satunya halaman modul ini yang terbuka untuk
semua orang -- **berikut keterangannya**. Dialihkan diam-diam sama
buruknya: di tengah demo, halaman yang berpindah sendiri tanpa sebab
terbaca sebagai kerusakan, bukan sebagai aturan yang sedang bekerja.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

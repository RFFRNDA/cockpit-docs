# tabel_spec

Deklarasi tabel kotak masuk milik `user`.

## Definition

- **Type:** Function
- **Namespace:** `inbox.views`

```python
def tabel_spec(user)
```

## Remarks

Kolom `dibuat_pada` jadi dua kotak tanggal, `judul` dan `pesan` masuk ke kotak
query tabel, semuanya tebakan `autodetect` dari field-nya (06 §3). Kolom
status memakai filter tulisan sendiri: "belum dibaca" adalah `dibaca_pada`
kosong, dan tebakan untuk field tanggal-waktu akan memberinya rentang tanggal.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |

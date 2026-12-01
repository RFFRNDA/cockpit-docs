# EscrowSimulatorView

Memicu kabar kustodian dari layar, untuk hari demo.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class EscrowSimulatorView
```

## Remarks

Ini satu-satunya bagian modul escrow yang tidak akan ikut ke produksi, dan
ia menolak dirinya sendiri di sana: kalau kustodian yang terpasang bukan
simulasi, view ini 403 sebelum melihat isi request. Penjaganya karena itu
dua lapis dan bukan satu -- scope simulator, lalu backend yang sedang dipakai.

Tanpa view ini demo tidak punya cara memperagakan jalur dua langkah: yang
terlihat penonton cuma pencairan yang menggantung di "sent to custodian"
tanpa pernah selesai, dan kesan yang tertinggal adalah alurnya rusak.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.SIMULATOR yang membatasi akses simulator kustodian. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memastikan backend escrow adalah mode simulasi lalu memicu catat_setoran, catat_eksekusi, atau catat_penolakan sesuai peristiwa pada permintaan POST. |

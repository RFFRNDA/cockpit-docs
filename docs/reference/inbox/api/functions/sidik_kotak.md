# sidik_kotak

Satu string yang berubah kapan pun isi kotak masuk `user` berubah.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def sidik_kotak(user)
```

## Remarks

Dipakai sebagai ETag panel: panel yang dibuka lagi tanpa kabar baru dijawab
304 tanpa merender atau mengirim daftarnya. Satu query agregat yang memakai
indeks `penerima`: baris baru menggeser `pk` terbesar, baris yang dibaca
menggeser `dibaca_pada` terbesar dan hitungan belum-dibaca, baris yang
dihapus menggeser total.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |

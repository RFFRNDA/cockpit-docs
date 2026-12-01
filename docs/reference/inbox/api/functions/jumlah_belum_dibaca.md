# jumlah_belum_dibaca

Jumlah pemberitahuan milik `user` yang belum dibaca, paling banyak `BADGE_BATAS + 1`.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def jumlah_belum_dibaca(user)
```

## Remarks

Dihitung di atas irisan, bukan seluruh baris: badge tidak pernah menulis
lebih dari "99+", jadi mencacah ribuan baris untuk angka yang akan dipotong
adalah kerja yang dibuang. 0 untuk yang belum login.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |

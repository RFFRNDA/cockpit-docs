# kirim

Catat satu pemberitahuan `notice` untuk `penerima`, sebuah user, dan kirim juga ke WhatsApp-nya bila ia mau.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def kirim(penerima, notice, url='', **values)
```

## Remarks

Mengembalikan baris `Notification` yang dibuat. `url` yang bukan path di situs ini ditolak dengan ValueError:
pengirimnya bug di kode pemanggil, bukan kondisi data, jadi diam-diam membuangnya akan menyembunyikan bug itu.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `penerima` | - | - |
| `notice` | - | - |
| `url` | - | `''` |
| `values` | - | `{}` |

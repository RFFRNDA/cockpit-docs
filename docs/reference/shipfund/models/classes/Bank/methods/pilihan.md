# pilihan

Bank yang boleh dipilih: yang aktif, plus yang sedang terpilih.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.models`
- **Class:** `Bank`

```python
def pilihan(terpilih_id=None)
```

## Remarks

Bagian kedua bukan kelonggaran melainkan syarat supaya dropdown-nya
tidak berbohong. Bank yang dinonaktifkan sesudah seorang investor
memilihnya tetap jadi isi kolomnya, dan daftar yang tidak memuatnya
membuat halaman memajang pilihan kosong untuk baris yang sebenarnya
terisi -- lalu menyimpannya kembali dalam keadaan itu.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `terpilih_id` | - | `None` |

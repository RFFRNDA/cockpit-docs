# boleh_membereskan

`pelaku` yang membereskan berkas berkategori itu?

## Definition

- **Type:** Function
- **Namespace:** `shipfund.views`

```python
def boleh_membereskan(pelaku, kategori)
```

## Remarks

Yang mengunggah sebuah kategori adalah yang membereskannya, jadi jawabannya
dibaca dari `Document.PENGUNGGAH` yang sudah ada dan bukan dari daftar kedua
-- kategori baru karena itu tidak menuntut satu pun `if` tambahan di berkas
ini. Kategori yang pengunggahnya bukan sisi PT PAL (KYC) tidak punya scope
dan dijawab False.

Berdiri sendiri karena dua yang memanggilnya harus sependapat: penjaga di
bawah yang menolak, dan halaman progres yang memilih menampilkan tombolnya.
Daftar kedua yang lupa ikut berubah membuat tombol yang tampil lalu ditolak
403 saat diklik.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `pelaku` | - | - |
| `kategori` | - | - |

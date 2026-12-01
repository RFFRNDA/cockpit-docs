# DocumentUploadView

Unggah satu berkas ke tempat yang membuktikannya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `View`

```python
class DocumentUploadView
```

## Remarks

Kategori dan induknya datang dari URL, bukan dari isian: halaman milestone
tahu ini bukti milestone dan tahu milestone mana. Yang boleh mengunggah
tiap kategori dibaca dari `Document.PENGUNGGAH`, jadi menambah kategori
baru tidak menuntut satu pun `if` tambahan di berkas ini.

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi kategori, izin pengunggah atau kepemilikan KYC investor, serta DocumentForm, lalu menyimpan Document dan mengarahkan ke halaman asal. |

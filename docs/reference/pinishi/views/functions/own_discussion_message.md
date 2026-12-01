# own_discussion_message

Pesan milik pengguna yang login; milik orang lain dijawab 404.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def own_discussion_message(request, pk)
```

## Remarks

Menyembunyikan tombolnya bukan kontrol akses (md_files/design/18 §11), jadi
kepemilikan diperiksa di sini, di samping izin tulis yang dijaga middleware.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

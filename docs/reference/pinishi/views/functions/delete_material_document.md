# delete_material_document

Hapus dokumen material. Sengaja POST-only, dikonfirmasi lewat `cspConfirm`.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def delete_material_document(request, pk)
```

## Remarks

`tab` dikirim form supaya pengguna kembali ke tab tempat ia menekan Hapus
-- drawer Materials atau tab Documents tingkat project -- bukan selalu
mendarat di satu tab yang sama.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

# doc_return_url

Alamat tujuan sesudah aksi dokumen: tab dashboard asal kalau dikirim, halaman dokumen kalau tidak.

## Definition

- **Type:** Function
- **Namespace:** `marketing.views`

```python
def doc_return_url(request, project_id)
```

## Remarks

Nilai `back_to_tab` dicocokkan ke daftar tetap, dan alamatnya dirakit dari URLConf,
jadi kiriman klien tidak bisa membelokkannya ke host lain.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | - |

# documents_context

Isi daftar dokumen, dipakai halaman dokumen dan tab Documents dashboard.

## Definition

- **Type:** Function
- **Namespace:** `marketing.views`

```python
def documents_context(request, project, back_to_tab='')
```

## Remarks

`back_to_tab` terisi kalau dirender di dashboard: form dan tautan aksinya membawa
nilai itu supaya pengguna pulang ke tab yang sama, bukan ke halaman dokumen.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project` | - | - |
| `back_to_tab` | - | `''` |

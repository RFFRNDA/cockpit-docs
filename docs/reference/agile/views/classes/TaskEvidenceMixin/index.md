# TaskEvidenceMixin

Simpan berkas bukti dari field `evidence` form Task, dan tampilkan yang sudah ada.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`

```python
class TaskEvidenceMixin
```

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Menyimpan form Task lalu membuat TaskAttachment secara bulk untuk berkas pada field evidence. |
| [get_context_data](methods/get_context_data.md) | Menambahkan daftar TaskAttachment milik task ke konteks template apabila objek sudah tersimpan. |

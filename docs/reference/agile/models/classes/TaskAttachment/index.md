# TaskAttachment

Bukti pengerjaan sebuah Task: dokumen, gambar, slide, atau halaman HTML.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `models.Model`

```python
class TaskAttachment
```

## Remarks

Bukan `TimeStampedModel`: lampiran tidak ikut berkas Excel papan SDLC, jadi
ia tidak butuh penanda baris import.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pengunggahan lampiran task yang diisi otomatis. |
| [file](attributes/file.md) | Berkas bukti pengerjaan task yang disimpan pada agile_task_attachments dengan validator dokumen bukti. |
| [filename](attributes/filename.md) | Properti yang mengembalikan nama berkas dasar dari path file lampiran. |
| [task](attributes/task.md) | Relasi ke Task pemilik lampiran. |
| [uploaded_by](attributes/uploaded_by.md) | Relasi ke pengguna yang mengunggah berkas bukti. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk mengurutkan lampiran berdasarkan created_at dan id. |

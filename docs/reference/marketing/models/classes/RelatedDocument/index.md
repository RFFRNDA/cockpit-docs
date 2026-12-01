# RelatedDocument

A project document: an uploaded file, or a link when there is no file.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class RelatedDocument
```

## Remarks

Its kind (`doc_type`) is read from the file's extension, or is a link; a
stored kind could say "pdf" for a spreadsheet and nothing checked it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan entri dokumen secara otomatis. |
| [doc_type](attributes/doc_type.md) | Properti yang menentukan jenis dokumen secara dinamis dari ekstensi file atau url_link. |
| [DOC_TYPES](attributes/DOC_TYPES.md) | Daftar pasangan tipe dokumen dan labelnya yang diizinkan pada modul Marketing. |
| [file](attributes/file.md) | Berkas dokumen yang diunggah dan divalidasi oleh validate_marketing_document. |
| [file_extension](attributes/file_extension.md) | Properti yang mengambil ekstensi huruf kecil dari nama file unggahan. |
| [file_name](attributes/file_name.md) | Properti yang mengambil nama berkas tanpa path direktori dari file unggahan. |
| [flow_step](attributes/flow_step.md) | Kunci langkah flow pra-kontrak terkait dokumen, atau kosong untuk dokumen umum. |
| [project](attributes/project.md) | Relasi opsional ke Project pemilik dokumen. |
| [summary](attributes/summary.md) | Ringkasan teks opsional mengenai isi dokumen. |
| [title](attributes/title.md) | Judul dokumen terkait proyek. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir entri dokumen secara otomatis. |
| [url_link](attributes/url_link.md) | Tautan URL eksternal opsional jika dokumen tidak berupa unggahan berkas. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_doc_type_display](methods/get_doc_type_display.md) | Mengembalikan label tampilan jenis dokumen dari KIND_LABELS berdasarkan nilai doc_type. |

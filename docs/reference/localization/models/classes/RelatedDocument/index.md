# RelatedDocument

A project document: an uploaded file, or a link when there is no file.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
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
| [created_at](attributes/created_at.md) | Waktu pembuatan record dokumen yang diisi otomatis saat dibuat. |
| [doc_type](attributes/doc_type.md) | Properti yang menurunkan jenis dokumen dari ekstensi `file` atau `url_link` via `document_kind`. |
| [DOC_TYPES](attributes/DOC_TYPES.md) | Daftar tuple `(kode, label)` untuk lima jenis dokumen utama (`pdf`, `picture`, `slide`, `url`, `other`). |
| [file](attributes/file.md) | Berkas dokumen yang diunggah ke folder `localization_documents/` dengan validasi dokumen. |
| [file_extension](attributes/file_extension.md) | Properti yang mengembalikan ekstensi berkas dalam huruf kecil, atau string kosong jika tidak ada. |
| [file_name](attributes/file_name.md) | Properti yang mengembalikan nama berkas tanpa path folder, atau string kosong jika tidak ada. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik dokumen. |
| [summary](attributes/summary.md) | Ringkasan atau deskripsi isi dokumen secara opsional. |
| [title](attributes/title.md) | Judul dokumen terkait proyek. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir dokumen yang diisi otomatis saat disimpan. |
| [url_link](attributes/url_link.md) | Tautan URL eksternal opsional apabila dokumen tidak berbentuk berkas unggahan. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_doc_type_display](methods/get_doc_type_display.md) | Mengembalikan label manusiawi untuk `doc_type` dari `KIND_LABELS`. |

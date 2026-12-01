# Attributes (RelatedDocument)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Waktu pembuatan record dokumen yang diisi otomatis saat dibuat. |
| [doc_type](doc_type.md) | - | Properti yang menurunkan jenis dokumen dari ekstensi `file` atau `url_link` via `document_kind`. |
| [DOC_TYPES](DOC_TYPES.md) | - | Daftar tuple `(kode, label)` untuk lima jenis dokumen utama (`pdf`, `picture`, `slide`, `url`, `other`). |
| [file](file.md) | - | Berkas dokumen yang diunggah ke folder `localization_documents/` dengan validasi dokumen. |
| [file_extension](file_extension.md) | - | Properti yang mengembalikan ekstensi berkas dalam huruf kecil, atau string kosong jika tidak ada. |
| [file_name](file_name.md) | - | Properti yang mengembalikan nama berkas tanpa path folder, atau string kosong jika tidak ada. |
| [project](project.md) | - | FK opsional ke `Project` pemilik dokumen. |
| [summary](summary.md) | - | Ringkasan atau deskripsi isi dokumen secara opsional. |
| [title](title.md) | - | Judul dokumen terkait proyek. |
| [updated_at](updated_at.md) | - | Waktu pembaruan terakhir dokumen yang diisi otomatis saat disimpan. |
| [url_link](url_link.md) | - | Tautan URL eksternal opsional apabila dokumen tidak berbentuk berkas unggahan. |

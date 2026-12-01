# Attributes (InvestmentDocument)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ai_summary](ai_summary.md) | - | Ringkasan otomatis dokumen yang dihasilkan AI dan bersifat opsional. |
| [category](category.md) | - | Kategori dokumen investasi sesuai pilihan pada CATEGORY_CHOICES. |
| [CATEGORY_CHOICES](CATEGORY_CHOICES.md) | - | Daftar pilihan kategori dokumen investasi mulai dari CONTRACT hingga SEA_TRIAL. |
| [file](file.md) | - | Berkas dokumen investasi yang diunggah dan divalidasi dengan validate_document. |
| [project](project.md) | - | Relasi ForeignKey ke Project pemilik dokumen investasi. |
| [title](title.md) | - | Judul dokumen investasi. |
| [uploaded_at](uploaded_at.md) | - | Waktu pengunggahan dokumen secara otomatis. |

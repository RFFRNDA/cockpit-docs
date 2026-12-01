# Attributes (GenericList)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [desc](desc.md) | `str` | Deskripsi ringkas yang ditampilkan di kepala halaman daftar generik. |
| [empty_hint](empty_hint.md) | `str` | Kalimat panduan yang menyertai ajakan mengisi tabel saat masih kosong. |
| [extra](extra.md) | `tuple[Column, ...]` | Tuple deklarasi Column tambahan khusus milik model di antara identifier dan created_at. |
| [filter_threshold](filter_threshold.md) | `int \| None` | Batas minimum jumlah baris agar bilah filter tampil dengan bawaan 0. |
| [identifier_lookup](identifier_lookup.md) | `tuple[str, ...]` | Tuple path lookup ORM yang digunakan kotak pencarian pada kolom identifier. |
| [model](model.md) | `type` | Kelas model Django yang ditampilkan oleh konfigurasi daftar ini. |
| [noun](noun.md) | `str` | Kata benda jamak untuk label jumlah baris pada TableSpec. |
| [prefetch](prefetch.md) | `tuple[str, ...]` | Tuple nama relasi balik untuk prefetch_related saat memuat queryset. |
| [related](related.md) | `tuple[str, ...]` | Tuple nama relasi untuk select_related saat memuat queryset. |
| [slug](slug.md) | `str` | Properti yang mengembalikan nama kelas model dalam huruf kecil sebagai pengenal URL. |
| [title](title.md) | `str` | Judul halaman yang ditampilkan untuk daftar generik ini. |

# Attributes (RecapResult)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [documents](documents.md) | `int` | Jumlah `FacilityUsageDocument` yang berhasil disimpan ke database. |
| [skipped_sheets](skipped_sheets.md) | `list` | Daftar judul sheet yang dilewati karena tidak memiliki kolom wajib dari `SHAPES`. |
| [stages](stages.md) | `int` | Jumlah `UpasStage` yang berhasil disimpan ke database. |
| [unread](unread.md) | `dict` | Kamus `{heading: jumlah sel terisi}` untuk kolom hitungan bank (`COUNTED`) yang tidak dibaca nilainya. |
| [usage_list](usage_list.md) | `FacilityUsageList \| None` | Instance `FacilityUsageList` yang tersimpan, atau None apabila impor gagal atau dibatalkan. |

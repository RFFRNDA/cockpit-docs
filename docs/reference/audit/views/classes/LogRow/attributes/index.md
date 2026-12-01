# Attributes (LogRow)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [access_query](access_query.md) | `str` | String query parameter saat berkas diunduh pada baris aksi ACCESS, atau string kosong untuk aksi lainnya. |
| [action_slug](action_slug.md) | `str` | Slug nama aksi non-terjemahan dari ACTION_SLUG untuk membentuk kelas CSS badge pada tampilan log. |
| [changes](changes.md) | `list` | Daftar tuple (nama_field, nilai_lama, nilai_baru) berisi ringkasan perubahan field, atau daftar kosong untuk baris unduhan. |
| [entry](entry.md) | `LogEntry` | Objek auditlog.models.LogEntry asli yang menjadi sumber baris log ini. |
| [is_system](is_system.md) | `bool` | Flag boolean yang bernilai True apabila perubahan berasal dari sistem tanpa aktor (who bernilai 'System'). |
| [notes](notes.md) | `list` | Daftar tuple (label, teks) berisi catatan tambahan yang dirakit dari additional_data berdasarkan NOTE_LABELS. |
| [who](who.md) | `str` | Nama pelaku aksi yang siap dicetak dari actor atau actor_email, atau 'System' bila tidak ada aktor. |

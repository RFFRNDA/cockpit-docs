# Attributes (LogEntryInduk)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [content_type](content_type.md) | - | Relasi ForeignKey ke ContentType yang mengidentifikasi tipe model objek induk. |
| [log_entry](log_entry.md) | - | Relasi ForeignKey ke baris auditlog.LogEntry yang ditautkan dengan objek induknya. |
| [object_pk](object_pk.md) | - | Nilai primary key objek induk yang disimpan sebagai teks agar tetap terhubung meskipun objek induknya sudah dihapus. |

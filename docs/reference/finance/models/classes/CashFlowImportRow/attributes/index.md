# Attributes (CashFlowImportRow)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [entry](entry.md) | - | OneToOneField (`CASCADE`) ke `CashFlowEntry` yang dibuat dari baris berkas impor ini. |
| [occurrence](occurrence.md) | - | PositiveIntegerField nomor urut kemunculan baris identik di dalam satu berkas impor. |
| [row_key](row_key.md) | - | CharField kunci hash kolom baris berkas impor untuk mencegah impor duplikat. |

# Attributes (ERPSourceBase)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [objects](objects.md) | - | Manager model berbasis GuardedQuerySet untuk membatasi akses baca baris hasil Sync ERP. |
| [source_id](source_id.md) | - | Primary key baris pada tabel sumber ERP bertipe BigIntegerField. |
| [source_table](source_table.md) | - | Nama tabel sumber pada ERP sepanjang maksimal 100 karakter tempat asal baris berasal. |
| [synced_at](synced_at.md) | - | Waktu Sync penanda asal baris ERP yang diperbarui otomatis setiap kali disimpan. |

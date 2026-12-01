# Attributes (ClickHouseColumn)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [compression_codec](compression_codec.md) | - | Nama codec kompresi kolom pada ClickHouse yang boleh kosong atau null. |
| [created_at](created_at.md) | - | Waktu pembuatan metadata kolom yang diisi otomatis saat baris pertama kali disimpan. |
| [default_expression](default_expression.md) | - | Ekspresi nilai default kolom pada ClickHouse yang boleh kosong atau null. |
| [is_primary_key](is_primary_key.md) | - | Penanda boolean apakah kolom merupakan bagian dari primary key tabel ClickHouse dengan default False. |
| [name](name.md) | - | Nama kolom pada tabel ClickHouse sepanjang maksimal 255 karakter. |
| [table](table.md) | - | Relasi ForeignKey ke model ClickHouseTable pemilik kolom dengan penghapusan cascade. |
| [type](type.md) | - | Tipe data kolom pada ClickHouse sepanjang maksimal 255 karakter. |

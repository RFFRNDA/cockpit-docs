# Attributes (ClickHouseTable)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Waktu pembuatan metadata tabel yang diisi otomatis saat baris pertama kali disimpan. |
| [database](database.md) | - | Relasi ForeignKey ke model ClickHouseDatabase pemilik tabel dengan penghapusan cascade. |
| [engine](engine.md) | - | Nama engine tabel ClickHouse sepanjang maksimal 255 karakter yang boleh dikosongkan. |
| [is_temporary](is_temporary.md) | - | Penanda boolean apakah tabel pada ClickHouse bersifat temporary dengan default False. |
| [is_view](is_view.md) | - | Penanda boolean apakah entitas tabel pada ClickHouse merupakan view dengan default False. |
| [name](name.md) | - | Nama tabel atau view pada ClickHouse sepanjang maksimal 255 karakter. |
| [row_count](row_count.md) | - | Jumlah baris pada tabel ClickHouse bertipe BigIntegerField dengan nilai default nol. |

# Attributes (Component)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | - | Kode internal produk pada ERP atau kode identifikasi komponen manual. |
| [is_manual](is_manual.md) | `bool` | Properti boolean yang bernilai True jika `source_table` bernilai `SOURCE_MANUAL`. |
| [last_currency](last_currency.md) | - | Kode mata uang dari harga pembelian terakhir yang dirangkum pada komponen. |
| [last_purchase_date](last_purchase_date.md) | - | Tanggal pembelian terakhir komponen berdasarkan catatan observasi pembelian. |
| [last_unit_price](last_unit_price.md) | - | Harga satuan terakhir yang dibayarkan untuk komponen. |
| [last_uom_name](last_uom_name.md) | - | Nama satuan ukur yang digunakan pada kuotasi harga pembelian terakhir. |
| [manual_count](manual_count.md) | - | Jumlah observasi harga manual yang dicatat terpisah dari `observation_count`. |
| [name](name.md) | - | Nama deskriptif komponen yang dapat dicari di Price Reference. |
| [objects](objects.md) | - | Manager model berbasis `GuardedQuerySet` untuk kueri `Component`. |
| [observation_count](observation_count.md) | - | Jumlah observasi harga dari riwayat pembelian ERP untuk komponen ini. |
| [refreshed_at](refreshed_at.md) | - | Timestamp terakhir kali baris ringkasan `Component` diperbarui. |
| [source_id](source_id.md) | - | ID rekaman sumber pada tabel ERP asal, atau null untuk komponen manual. |
| [source_label](source_label.md) | `str` | Properti label asal sumber data komponen berdasarkan `SOURCE_LABELS`. |
| [source_table](source_table.md) | - | Penanda tabel asal komponen dengan bawaan `SOURCE_PRODUCT`. |
| [uom_name](uom_name.md) | - | Satuan stok standar komponen di gudang atau katalog ERP. |

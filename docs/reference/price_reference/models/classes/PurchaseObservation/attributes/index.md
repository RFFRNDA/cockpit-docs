# Attributes (PurchaseObservation)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [component](component.md) | - | Relasi ForeignKey ke `Component` pemilik observasi harga ini. |
| [currency](currency.md) | - | Kode mata uang untuk harga satuan pada observasi pembelian atau kuotasi. |
| [entered_at](entered_at.md) | - | Timestamp kapan entri harga manual dimasukkan oleh pengguna. |
| [entered_by](entered_by.md) | - | Relasi ForeignKey opsional ke pengguna yang menginput harga manual. |
| [is_manual](is_manual.md) | `bool` | Properti boolean yang bernilai True jika `source_table` bernilai `SOURCE_MANUAL`. |
| [note](note.md) | - | Keterangan sumber angka harga manual seperti nomor kuotasi, email, atau telepon. |
| [objects](objects.md) | - | Manager model berbasis `GuardedQuerySet` untuk kueri `PurchaseObservation`. |
| [order_date](order_date.md) | - | Tanggal Purchase Order atau tanggal kuotasi harga. |
| [order_ref](order_ref.md) | - | Nomor referensi Purchase Order di ERP atau referensi kuotasi manual. |
| [order_state](order_state.md) | - | Status Purchase Order pada ERP untuk observasi harga pembelian. |
| [quantity](quantity.md) | - | Kuantitas komponen yang dibeli atau dikutip pada observasi harga. |
| [source_id](source_id.md) | - | ID baris sumber pada ERP, atau null untuk observasi harga manual. |
| [source_label](source_label.md) | `str` | Properti label asal sumber observasi berdasarkan `SOURCE_LABELS`. |
| [source_table](source_table.md) | - | Penanda tabel asal observasi harga dengan bawaan `SOURCE_PURCHASE_ORDER_LINE`. |
| [unit_price](unit_price.md) | - | Nilai harga satuan hingga 20 digit dengan 4 angka desimal. |
| [uom_name](uom_name.md) | - | Nama satuan ukur yang digunakan pada harga satuan observasi ini. |
| [vendor_name](vendor_name.md) | - | Nama vendor pada baris pembelian atau kuotasi harga terkait. |

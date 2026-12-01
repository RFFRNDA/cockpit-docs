# Attributes (PurchaseOrder)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [incoterm](incoterm.md) | - | Kode incoterm pengiriman kargo internasional sesuai `INCOTERM_CHOICES`. |
| [INCOTERM_CHOICES](INCOTERM_CHOICES.md) | - | Daftar pilihan incoterm pengiriman barang internasional untuk PO impor. |
| [material](material.md) | - | Nama material atau komponen pada Purchase Order impor. |
| [po](po.md) | - | Kode atau nomor unik Purchase Order. |
| [priority](priority.md) | - | Tingkat prioritas PO sesuai `PRIORITY_CHOICES` dengan bawaan `'Normal'`. |
| [PRIORITY_CHOICES](PRIORITY_CHOICES.md) | - | Daftar pilihan tingkat prioritas PO antara `'Critical'`, `'High'`, dan `'Normal'`. |
| [qty](qty.md) | - | Jumlah unit material yang dipesan pada PO. |
| [stage](stage.md) | - | Name of the stage the PO is at. |
| [stage_index](stage_index.md) | - | Indeks posisi tahapan workflow PO saat ini pada rentang 0 sampai `LAST_STAGE`. |
| [supplier](supplier.md) | - | Relasi ForeignKey ke `Supplier` penyedia PO ini. |
| [vessel](vessel.md) | - | Nama kapal pengangkut atau keterangan kargo pengiriman. |

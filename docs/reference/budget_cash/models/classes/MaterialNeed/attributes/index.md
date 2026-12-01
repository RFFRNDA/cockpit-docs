# Attributes (MaterialNeed)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [advice](advice.md) | - | Atribut dinamis rekomendasi tindakan untuk material pada hari pembacaan halaman (diisi `MaterialPicture`). |
| [control_account](control_account.md) | - | ForeignKey (`CASCADE`) ke `ControlAccount` baris IPP pemilik kebutuhan material ini. |
| [days_late](days_late.md) | - | Atribut dinamis jumlah hari keterlambatan langkah pengadaan terhadap tenggat (diisi `MaterialPicture`). |
| [days_past_due](days_past_due.md) | - | Atribut dinamis selisih hari sejak tanggal batas PO atau tanggal kebutuhan material (diisi `MaterialPicture`). |
| [due_on](due_on.md) | - | Atribut dinamis tanggal tenggat langkah berikutnya (batas PO saat kurang atau `needed_on` saat penuh). |
| [erp_mto_line_id](erp_mto_line_id.md) | - | BigIntegerField unik ID baris MTO (`shipyard_mrp_material.id`) di ERP. |
| [last_ordered_on](last_ordered_on.md) | - | DateField opsional tanggal persetujuan PO terbaru untuk material ini. |
| [last_received_on](last_received_on.md) | - | DateField opsional tanggal serah terima terbaru yang tercatat di gudang pada penerimaan PO. |
| [missing_kg](missing_kg.md) | - | Property sisa berat material yang belum dipesan dalam kg, atau `None` jika baris tidak memiliki berat rencana. |
| [name](name.md) | - | CharField nama material pada baris MTO. |
| [needed_on](needed_on.md) | - | DateField opsional tanggal kebutuhan paling awal (`schedule_date`) dari PR yang dibuat untuk material ini. |
| [objects](objects.md) | - | Manager default `MaterialNeed` berbasis `GuardedQuerySet`. |
| [order_by](order_by.md) | - | Atribut dinamis tanggal batas penempatan PO untuk mengurutkan prioritas order (diisi `MaterialPicture`). |
| [ordered_idr](ordered_idr.md) | - | DecimalField total nilai rupiah dari baris PO berharga yang disetujui untuk material ini. |
| [ordered_qty](ordered_qty.md) | - | DecimalField total kuantitas yang sudah dipesan pada PO yang disetujui. |
| [other_unit_lines](other_unit_lines.md) | - | PositiveIntegerField jumlah baris PO dengan satuan berbeda dari MTO yang dilewati dari perbandingan kuantitas. |
| [over](over.md) | - | Property kelebihan kuantitas yang dipesan di atas `planned_qty` (minimal nol). |
| [overdue](overdue.md) | - | Past `due_on` with some of it not yet received; False until `materials.MaterialPicture` has dated it. |
| [planned_kg](planned_kg.md) | - | DecimalField opsional berat rencana kebutuhan material dalam satuan kg. |
| [planned_price](planned_price.md) | - | DecimalField opsional harga satuan rencana pada MTO dalam rupiah per satuan beli. |
| [planned_qty](planned_qty.md) | - | DecimalField kuantitas kebutuhan rencana material dalam satuan beli PO. |
| [planned_t](planned_t.md) | - | Property yang mengonversi `planned_kg` ke satuan ton (`planned_kg / 1000`), atau `None` jika kosong. |
| [priced_qty](priced_qty.md) | - | DecimalField kuantitas dari baris PO berharga yang menjadi penyebut perhitungan `unit_price`. |
| [procurement_stage](procurement_stage.md) | - | CharField pilihan `ProcurementStage` yang mencatat tahapan terjauh PR material saat sinkronisasi terakhir. |
| [received_qty](received_qty.md) | - | DecimalField kuantitas bersih yang sudah diterima pada PO terkait setelah dikurangi retur. |
| [short_qty](short_qty.md) | - | Property sisa kuantitas rencana yang belum dipesan (`max(planned_qty - ordered_qty, 0)`). |
| [unit](unit.md) | - | CharField opsional satuan beli material pada baris PO dan MTO. |
| [unit_price](unit_price.md) | - | Rupiah per purchase unit: what its PO lines paid, else the MTO's own price; None when neither has one. |
| [unreceived_qty](unreceived_qty.md) | - | Property sisa kuantitas rencana yang belum diterima (`max(planned_qty - received_qty, 0)`). |

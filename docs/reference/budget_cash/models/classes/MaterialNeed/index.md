# MaterialNeed

One material of an IPP line's material take-off (MTO), against what has been ordered and received for it.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.models`
- **Bases:** `models.Model`

```python
class MaterialNeed
```

## Remarks

Not a copy of an ERP table, which this repo does not keep: the ERP holds the
need (MTO), the request (PR), the order (PO), and the receipt apart, joined only
by foreign keys, and has this line in no table of its own. The ETL builds it from that
chain (`budget_cash/materials.py`) and replaces a project's whole set on every
run, as it does `ControlAccountMonth`. Lateness, price per ton, and the
forecast are not stored: they depend on the day the page is read.

Quantities are in the unit the PO lines use, which the MTO holds as its second
unit. Weight is kept only when the MTO counts the material in kg.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [advice](attributes/advice.md) | Atribut dinamis rekomendasi tindakan untuk material pada hari pembacaan halaman (diisi `MaterialPicture`). |
| [control_account](attributes/control_account.md) | ForeignKey (`CASCADE`) ke `ControlAccount` baris IPP pemilik kebutuhan material ini. |
| [days_late](attributes/days_late.md) | Atribut dinamis jumlah hari keterlambatan langkah pengadaan terhadap tenggat (diisi `MaterialPicture`). |
| [days_past_due](attributes/days_past_due.md) | Atribut dinamis selisih hari sejak tanggal batas PO atau tanggal kebutuhan material (diisi `MaterialPicture`). |
| [due_on](attributes/due_on.md) | Atribut dinamis tanggal tenggat langkah berikutnya (batas PO saat kurang atau `needed_on` saat penuh). |
| [erp_mto_line_id](attributes/erp_mto_line_id.md) | BigIntegerField unik ID baris MTO (`shipyard_mrp_material.id`) di ERP. |
| [last_ordered_on](attributes/last_ordered_on.md) | DateField opsional tanggal persetujuan PO terbaru untuk material ini. |
| [last_received_on](attributes/last_received_on.md) | DateField opsional tanggal serah terima terbaru yang tercatat di gudang pada penerimaan PO. |
| [missing_kg](attributes/missing_kg.md) | Property sisa berat material yang belum dipesan dalam kg, atau `None` jika baris tidak memiliki berat rencana. |
| [name](attributes/name.md) | CharField nama material pada baris MTO. |
| [needed_on](attributes/needed_on.md) | DateField opsional tanggal kebutuhan paling awal (`schedule_date`) dari PR yang dibuat untuk material ini. |
| [objects](attributes/objects.md) | Manager default `MaterialNeed` berbasis `GuardedQuerySet`. |
| [order_by](attributes/order_by.md) | Atribut dinamis tanggal batas penempatan PO untuk mengurutkan prioritas order (diisi `MaterialPicture`). |
| [ordered_idr](attributes/ordered_idr.md) | DecimalField total nilai rupiah dari baris PO berharga yang disetujui untuk material ini. |
| [ordered_qty](attributes/ordered_qty.md) | DecimalField total kuantitas yang sudah dipesan pada PO yang disetujui. |
| [other_unit_lines](attributes/other_unit_lines.md) | PositiveIntegerField jumlah baris PO dengan satuan berbeda dari MTO yang dilewati dari perbandingan kuantitas. |
| [over](attributes/over.md) | Property kelebihan kuantitas yang dipesan di atas `planned_qty` (minimal nol). |
| [overdue](attributes/overdue.md) | Past `due_on` with some of it not yet received; False until `materials.MaterialPicture` has dated it. |
| [planned_kg](attributes/planned_kg.md) | DecimalField opsional berat rencana kebutuhan material dalam satuan kg. |
| [planned_price](attributes/planned_price.md) | DecimalField opsional harga satuan rencana pada MTO dalam rupiah per satuan beli. |
| [planned_qty](attributes/planned_qty.md) | DecimalField kuantitas kebutuhan rencana material dalam satuan beli PO. |
| [planned_t](attributes/planned_t.md) | Property yang mengonversi `planned_kg` ke satuan ton (`planned_kg / 1000`), atau `None` jika kosong. |
| [priced_qty](attributes/priced_qty.md) | DecimalField kuantitas dari baris PO berharga yang menjadi penyebut perhitungan `unit_price`. |
| [procurement_stage](attributes/procurement_stage.md) | CharField pilihan `ProcurementStage` yang mencatat tahapan terjauh PR material saat sinkronisasi terakhir. |
| [received_qty](attributes/received_qty.md) | DecimalField kuantitas bersih yang sudah diterima pada PO terkait setelah dikurangi retur. |
| [short_qty](attributes/short_qty.md) | Property sisa kuantitas rencana yang belum dipesan (`max(planned_qty - ordered_qty, 0)`). |
| [unit](attributes/unit.md) | CharField opsional satuan beli material pada baris PO dan MTO. |
| [unit_price](attributes/unit_price.md) | Rupiah per purchase unit: what its PO lines paid, else the MTO's own price; None when neither has one. |
| [unreceived_qty](attributes/unreceived_qty.md) | Property sisa kuantitas rencana yang belum diterima (`max(planned_qty - received_qty, 0)`). |

## Methods

| Method | Description |
| :--- | :--- |
| [kg](methods/kg.md) | `quantity` in the purchase unit as kg, by this line's own weight per unit; None without a weight. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan default berdasarkan `control_account`, `needed_on`, dan `pk`. |

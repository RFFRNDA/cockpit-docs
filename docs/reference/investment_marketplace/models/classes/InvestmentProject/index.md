# InvestmentProject

A funding campaign for one purchase order.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class InvestmentProject
```

## Remarks

`status` holds only the workflow step someone chose. "Fully funded" is not
stored: it is `funding_stage`, read from the investments and the funding
adjustments, because a stored total and a stored FUNDED drifted from the
rows they summarised.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [campaign_period](attributes/campaign_period.md) | Properti yang memformat rentang `start_date` dan `end_date` campaign menjadi string periode atau '-' jika keduanya kosong. |
| [component](attributes/component.md) | Properti yang mengambil objek komponen dari relasi `purchase_order` terkait atau `None` jika rantai relasi tidak tersedia. |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan campaign secara otomatis. |
| [currency](attributes/currency.md) | Kode mata uang campaign berdasarkan `CURRENCY_CHOICES` dengan nilai bawaan 'USD'. |
| [CURRENCY_CHOICES](attributes/CURRENCY_CHOICES.md) | Daftar pilihan mata uang yang didukung pada campaign (`USD`, `IDR`, `EUR`). |
| [currency_symbol](attributes/currency_symbol.md) | Properti yang mengembalikan simbol mata uang ('Rp', '€', atau '$') sesuai nilai `currency`. |
| [description](attributes/description.md) | Deskripsi teks mengenai detail campaign pendanaan. |
| [end_date](attributes/end_date.md) | Tanggal berakhirnya periode penggalangan dana campaign yang bersifat opsional. |
| [FUNDED](attributes/FUNDED.md) | Konstanta string `'FUNDED'` untuk menandai stage pendanaan campaign yang telah mencapai target. |
| [FUNDED_LABEL](attributes/FUNDED_LABEL.md) | Label tampilan terjemahan untuk stage `'FUNDED'` yaitu `'Fully Funded'`. |
| [funding_received](attributes/funding_received.md) | Investments plus funding adjustments, rounds included. |
| [funding_stage](attributes/funding_stage.md) | `status`, except an ACTIVE campaign whose funding reaches the target reads FUNDED. |
| [funding_target](attributes/funding_target.md) | Target nominal dana yang ingin dihimpun campaign dengan nilai bawaan 0.00. |
| [goods_receipt_status](attributes/goods_receipt_status.md) | Properti yang menurunkan status penerimaan barang dari status kebutuhan pengadaan pada PO terkait. |
| [invoice_status](attributes/invoice_status.md) | Properti yang membaca status `Invoice` terkait dari modul `payment_gateway` berdasarkan proyek dan nomor PO, atau `'Not Invoiced'` jika tidak ditemukan. |
| [lead_time](attributes/lead_time.md) | Properti yang mengambil waktu tunggu pengiriman (`lead_time_days`) dari rute vendor terpilih atau penawaran awal vendor pada PO terkait. |
| [minimum_ticket](attributes/minimum_ticket.md) | Nominal investasi minimum yang diizinkan untuk satu transaksi pada campaign. |
| [objects](attributes/objects.md) | Manager default model `InvestmentProject` yang dibangun dari `InvestmentProjectQuerySet`. |
| [payment_status](attributes/payment_status.md) | Properti yang mengembalikan `'Disbursed / Paid'` bila ada package terkait berstatus `'DISBURSED'`, atau `'Pending Disbursement'` jika belum. |
| [po_amount](attributes/po_amount.md) | Properti yang mengembalikan total nilai PO terkait menggunakan fungsi `purchase_order_amount()`. |
| [progress_percentage](attributes/progress_percentage.md) | Properti yang menghitung persentase capaian `funding_received` terhadap `funding_target` dengan batas maksimum 100.0. |
| [project](attributes/project.md) | Relasi ForeignKey opsional ke `pinishi.models.Project` tempat campaign bernaung. |
| [project_name](attributes/project_name.md) | Properti yang mengembalikan nama proyek dari kebutuhan PO terkait, atau dari atribut `project` jika tersedia. |
| [purchase_order](attributes/purchase_order.md) | Relasi OneToOne opsional ke PO (`scm.PurchaseOrderIssue`) yang didanai oleh campaign ini. |
| [risk_level](attributes/risk_level.md) | Tingkat risiko campaign berdasarkan `RISK_LEVELS` dengan nilai bawaan 'MEDIUM'. |
| [RISK_LEVELS](attributes/RISK_LEVELS.md) | Daftar pilihan tingkat risiko campaign (`LOW`, `MEDIUM`, `HIGH`). |
| [roi_estimation](attributes/roi_estimation.md) | Estimasi persentase imbal hasil (ROI) campaign dalam desimal. |
| [shipment_status](attributes/shipment_status.md) | Properti yang menurunkan status pengiriman komponen dari status kebutuhan pengadaan pada PO terkait. |
| [start_date](attributes/start_date.md) | Tanggal dimulainya penggalangan dana campaign yang bersifat opsional. |
| [status](attributes/status.md) | Status alur kerja campaign yang dipilih berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'DRAFT'. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status alur kerja campaign (`DRAFT`, `ACTIVE`, `COMPLETED`, `CANCELLED`). |
| [target_arrival_date](attributes/target_arrival_date.md) | Properti yang mengambil tanggal target kedatangan komponen dari kebutuhan PO terkait atau `None` jika tidak tersedia. |
| [title](attributes/title.md) | Judul campaign pendanaan. |
| [updated_at](attributes/updated_at.md) | Timestamp waktu pembaruan terakhir data campaign secara otomatis. |
| [vendor](attributes/vendor.md) | Properti yang mengambil objek vendor dari penawaran pada `purchase_order` terkait atau `None` jika tidak tersedia. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi urutan `start_date` dan `end_date`, kesesuaian proyek pada `purchase_order` dengan `project`, serta batas maksimum `funding_target` sebesar 70% dari `po_amount`. |
| [get_funding_stage_display](methods/get_funding_stage_display.md) | Mengembalikan label tampilan stage pendanaan (`FUNDED_LABEL` saat terpenuhi penuh, atau label dari `status`). |
| [save](methods/save.md) | Menjalankan `full_clean()` untuk memvalidasi seluruh aturan model sebelum menyimpan instance `InvestmentProject`. |

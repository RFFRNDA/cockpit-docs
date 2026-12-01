# Attributes (SyncRun)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [components_written](components_written.md) | - | Jumlah baris `Component` yang ditulis selama proses sinkronisasi. |
| [finished_at](finished_at.md) | - | Timestamp waktu selesainya proses sinkronisasi dari ERP. |
| [lines_read](lines_read.md) | - | Jumlah baris pembelian yang dibaca dari sumber ERP selama sinkronisasi. |
| [observations_written](observations_written.md) | - | Jumlah baris `PurchaseObservation` yang ditulis selama sinkronisasi. |
| [queries](queries.md) | - | Jumlah kueri yang dieksekusi selama satu proses sinkronisasi. |
| [read_since](read_since.md) | - | Batas waktu awal pembacaan data ERP pada proses sync, atau null untuk penarikan penuh. |
| [started_at](started_at.md) | - | Timestamp waktu dimulainya proses sinkronisasi. |
| [triggered_by](triggered_by.md) | - | Identitas pemicu eksekusi proses sinkronisasi. |
| [watermark](watermark.md) | - | Batas waktu acuan bagi proses sync inkremental berikutnya, atau null jika sync tidak selesai penuh. |
| [WATERMARK_MARGIN](WATERMARK_MARGIN.md) | - | Rentang mundur 1 jam dari waktu mulai proses sync untuk menentukan batas watermark berikutnya. |

# Functions (import_monitoring.views)

| Function | Description |
| :--- | :--- |
| [alerts_queue](alerts_queue.md) | Merender halaman antrean notifikasi pada template `import_monitoring/alerts_queue.html`. |
| [api_add_po](api_add_po.md) | Endpoint POST untuk membuat atau memperbarui `PurchaseOrder` beserta jadwal awal semua tahapnya serta mencatat `NotificationAlert`. |
| [api_add_po_schedule](api_add_po_schedule.md) | Endpoint POST untuk membuat atau memperbarui `PurchaseOrderSchedule` pada pasangan PO dan `stage_index` tertentu. |
| [api_add_supplier](api_add_supplier.md) | Endpoint POST untuk mendaftarkan atau memperbarui data `Supplier` dan mencatat peristiwa ke `NotificationAlert`. |
| [api_add_supplier_progress](api_add_supplier_progress.md) | Endpoint POST multipart atau JSON untuk menambah `SupplierProgress` dan membuat `NotificationAlert` bila ada `delay_reason`. |
| [api_advance_po](api_advance_po.md) | Endpoint POST untuk menaikkan `stage_index` PO satu tahap, mengisi `actual_date` jadwal tahap baru, dan membuat `NotificationAlert`. |
| [api_approve_doc](api_approve_doc.md) | Endpoint POST untuk mengubah status `Document` menjadi `'Approved'` dan mengantrekan `NotificationAlert`. |
| [api_clear_alerts](api_clear_alerts.md) | Endpoint POST untuk menghapus seluruh baris pada `NotificationAlert`. |
| [api_delete_po_schedule](api_delete_po_schedule.md) | Endpoint POST atau DELETE untuk menghapus baris `PurchaseOrderSchedule` berdasarkan ID-nya. |
| [api_delete_supplier_progress](api_delete_supplier_progress.md) | Endpoint POST atau DELETE untuk menghapus catatan `SupplierProgress` berdasarkan ID-nya. |
| [api_get_initial_data](api_get_initial_data.md) | Returns all data stores formatted as JSON. |
| [api_log_warehouse](api_log_warehouse.md) | Endpoint POST untuk mencatat `WarehouseReceivingLog` dan membuat `NotificationAlert` sesuai hasil `qc_status`. |
| [api_pay_pib](api_pay_pib.md) | Settle the tax of one PIB filing of a PO: the one named by `filingId`, else the PO's latest unpaid one. |
| [api_reject_doc](api_reject_doc.md) | Endpoint POST untuk mengubah status `Document` menjadi `'Revision'` dan mengantrekan `NotificationAlert`. |
| [api_reject_po](api_reject_po.md) | Endpoint POST untuk mencatat peringatan NCR ke `NotificationAlert` pada antrean WhatsApp atas PO terkait. |
| [api_release_sppb](api_release_sppb.md) | Endpoint POST untuk menerbitkan nomor SPPB dan status `'Cleared'` pada `CustomsDeclaration` yang sudah lunas pajak serta memindahkan PO ke `LAST_STAGE`. |
| [api_reset_po](api_reset_po.md) | Endpoint POST untuk mengatur ulang `stage_index` PO ke 0 dan mengosongkan `actual_date` jadwal tahap di atas tahap awal. |
| [api_schedule_inspection](api_schedule_inspection.md) | Endpoint POST untuk mencatat `NotificationAlert` penjadwalan inspeksi QC atas sebuah PO. |
| [api_update_po_schedule](api_update_po_schedule.md) | Endpoint POST untuk memperbarui tahap, tanggal rencana/aktual, atau catatan pada `PurchaseOrderSchedule`. |
| [api_update_supplier_progress](api_update_supplier_progress.md) | Endpoint POST untuk memperbarui data dan lampiran media pada catatan `SupplierProgress` yang sudah ada. |
| [api_upload_doc](api_upload_doc.md) | Endpoint POST untuk memvalidasi unggahan berkas, membuat `Document` berstatus `'Checking'`, dan mengirim `NotificationAlert`. |
| [customs_declaration](customs_declaration.md) | The declaration a customs request acts on, or None. |
| [customs_portal](customs_portal.md) | Merender halaman portal kepabeanan `import_monitoring/customs_portal.html` beserta data `customs_tax_rates`. |
| [customs_tax_rates](customs_tax_rates.md) | Tarif pajak impor beserta bentuk persennya untuk label di halaman. |
| [dashboard](dashboard.md) | Merender halaman ringkasan monitoring impor pada template `import_monitoring/overview.html`. |
| [document_control](document_control.md) | Merender halaman kontrol dokumen impor pada template `import_monitoring/document_control.html`. |
| [import_master](import_master.md) | Merender halaman master supplier dan PO impor pada template `import_monitoring/import_master.html`. |
| [po_monitor](po_monitor.md) | Merender halaman pemantauan Purchase Order impor pada template `import_monitoring/po_monitor.html`. |
| [supplier_progress](supplier_progress.md) | Merender halaman progres fabrikasi supplier pada template `import_monitoring/supplier_progress.html`. |
| [warehouse_yard](warehouse_yard.md) | Merender halaman penerimaan gudang dan yard QC pada template `import_monitoring/warehouse_yard.html`. |
| [workflow](workflow.md) | Merender halaman alur kerja monitoring impor pada template `import_monitoring/workflow.html` dengan daftar `STAGES`. |
| [workflow_stage](workflow_stage.md) | The stage index `text` names, or None when it is no stage of the workflow. |

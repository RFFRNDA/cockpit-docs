# Attributes (WarehouseReceivingLog)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [bin](bin.md) | - | Lokasi rak atau bin penyimpanan barang di yard atau warehouse. |
| [gate_id](gate_id.md) | - | ID unik pencatatan penerimaan barang di gerbang yard. |
| [inspector](inspector.md) | - | Nama petugas inspektur QC yang memeriksa barang masuk. |
| [po](po.md) | - | Relasi ForeignKey ke `PurchaseOrder` yang diterima di gudang. |
| [qc_status](qc_status.md) | - | Status hasil pemeriksaan QC penerimaan barang dengan bawaan `'PASSED'`. |

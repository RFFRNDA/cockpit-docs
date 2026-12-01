# WarehouseReceivingLog

Warehouse Receiving & Yard QC Model (Module 7).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class WarehouseReceivingLog
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bin](attributes/bin.md) | Lokasi rak atau bin penyimpanan barang di yard atau warehouse. |
| [gate_id](attributes/gate_id.md) | ID unik pencatatan penerimaan barang di gerbang yard. |
| [inspector](attributes/inspector.md) | Nama petugas inspektur QC yang memeriksa barang masuk. |
| [po](attributes/po.md) | Relasi ForeignKey ke `PurchaseOrder` yang diterima di gudang. |
| [qc_status](attributes/qc_status.md) | Status hasil pemeriksaan QC penerimaan barang dengan bawaan `'PASSED'`. |

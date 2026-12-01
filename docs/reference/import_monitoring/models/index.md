# import_monitoring.models

Model pemantauan impor yang meliputi master supplier, PO impor dan jadwal tahapannya, progres fabrikasi, kontrol dokumen, deklarasi PIB, log penerimaan gudang, dan antrean notifikasi.

## Definition

- **Type:** Module
- **Module:** Import Monitoring
- **Namespace:** `import_monitoring.models`

## Classes

| Class | Description |
| :--- | :--- |
| [CustomsDeclaration](classes/CustomsDeclaration/index.md) | Customs Clearance Model (Module 6). |
| [Document](classes/Document/index.md) | Document Control Model (Module 5). |
| [NotificationAlert](classes/NotificationAlert/index.md) | Notification event logs (Module 8). |
| [PurchaseOrder](classes/PurchaseOrder/index.md) | Purchase Order Monitoring Model (Module 2). |
| [PurchaseOrderSchedule](classes/PurchaseOrderSchedule/index.md) | Tracks planned vs actual dates for each workflow stage of a Purchase Order. |
| [Supplier](classes/Supplier/index.md) | Supplier Master Registry (Module 1). |
| [SupplierProgress](classes/SupplierProgress/index.md) | Supplier Fabrication Progress (Module 3). |
| [WarehouseReceivingLog](classes/WarehouseReceivingLog/index.md) | Warehouse Receiving & Yard QC Model (Module 7). |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [LAST_STAGE](attributes/LAST_STAGE.md) | Indeks tahap terakhir pada tuple `STAGES`. |
| [STAGES](attributes/STAGES.md) | Tuple urutan nama tahapan workflow yang dilalui setiap `PurchaseOrder` impor. |

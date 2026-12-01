# monitoring.models

Model data kategori, tahapan proses, elemen kapal, laporan progres, serta helper lifecycle untuk aplikasi Monitoring.

## Definition

- **Type:** Module
- **Module:** Monitoring
- **Namespace:** `monitoring.models`

## Classes

| Class | Description |
| :--- | :--- |
| [Category](classes/Category/index.md) | Model kategori elemen kapal yang mengelompokkan template tahapan lifecycle. |
| [CategoryStage](classes/CategoryStage/index.md) | Model definisi tahapan proses berurutan yang dimiliki suatu `Category`. |
| [ProcessStage](classes/ProcessStage/index.md) | Model tahapan lifecycle aktual milik sebuah `ShipElement` beserta status dan tanggal penyelesaiannya. |
| [ProgressReport](classes/ProgressReport/index.md) | Model catatan laporan berkala kenaikan progres fisik untuk sebuah `ShipElement`. |
| [ShipElement](classes/ShipElement/index.md) | Model elemen atau komponen kapal yang dipantau jadwal, bobot, kesiapan material, QC, biaya, dan status kesehatannya. |

## Functions

| Function | Description |
| :--- | :--- |
| [initialize_lifecycles](functions/initialize_lifecycles.md) | Give every element in `elements` that has no stage yet the stages of its category, in `order`. |
| [with_latest_completed_stage](functions/with_latest_completed_stage.md) | Annotate a ShipElement queryset so latest_completed_stage needs no query per row. |

# monitoring.views

View dashboard, Gantt chart, detail elemen, dan form CRUD untuk elemen, laporan progres, serta tahapan proses di aplikasi Monitoring.

## Definition

- **Type:** Module
- **Module:** Monitoring
- **Namespace:** `monitoring.views`

## Classes

| Class | Description |
| :--- | :--- |
| [ElementCreateView](classes/ElementCreateView/index.md) | View berbasis kelas untuk membuat data `ShipElement` baru. |
| [ElementDeleteView](classes/ElementDeleteView/index.md) | View berbasis kelas untuk menghapus `ShipElement`. |
| [ElementDetailView](classes/ElementDetailView/index.md) | View detail `ShipElement` yang menampilkan tahapan lifecycle dan riwayat laporan progresnya. |
| [ElementUpdateView](classes/ElementUpdateView/index.md) | View berbasis kelas untuk mengubah data `ShipElement`. |
| [ProcessStageUpdateView](classes/ProcessStageUpdateView/index.md) | View berbasis kelas untuk memperbarui status dan catatan sebuah `ProcessStage`. |
| [ReportCreateView](classes/ReportCreateView/index.md) | View berbasis kelas untuk menambahkan `ProgressReport` baru dan memperbarui persentase progres elemen terkait. |

## Functions

| Function | Description |
| :--- | :--- |
| [dashboard](functions/dashboard.md) | View utama dashboard Monitoring yang menginisialisasi lifecycle elemen dan menghitung ringkasan anggaran serta rasio status kesehatan elemen. |
| [gantt_chart](functions/gantt_chart.md) | View halaman Gantt chart yang menyiapkan data jadwal rencana dan progres `ShipElement` untuk template. |

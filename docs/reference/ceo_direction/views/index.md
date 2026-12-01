# ceo_direction.views

View dashboard, Gantt chart, CRUD elemen arah strategis, laporan progres, tahapan proses, serta komentar dan balasan CEO.

## Definition

- **Type:** Module
- **Module:** CEO Direction
- **Namespace:** `ceo_direction.views`

## Classes

| Class | Description |
| :--- | :--- |
| [ElementCreateView](classes/ElementCreateView/index.md) | CreateView untuk menambahkan StrategicDirection baru menggunakan StrategicDirectionCreateForm. |
| [ElementDeleteView](classes/ElementDeleteView/index.md) | DeleteView untuk menghapus satu instance StrategicDirection. |
| [ElementDetailView](classes/ElementDetailView/index.md) | DetailView untuk menampilkan rincian satu StrategicDirection beserta tahapan proses dan laporan progresnya. |
| [ElementUpdateView](classes/ElementUpdateView/index.md) | UpdateView untuk mengubah data StrategicDirection menggunakan StrategicDirectionForm. |
| [ProcessStageUpdateView](classes/ProcessStageUpdateView/index.md) | UpdateView untuk memperbarui status dan catatan satu ProcessStage. |
| [ReportCreateView](classes/ReportCreateView/index.md) | CreateView untuk menambahkan ProgressReport baru pada satu StrategicDirection. |

## Functions

| Function | Description |
| :--- | :--- |
| [ceo_comment_create](functions/ceo_comment_create.md) | View untuk membuat CeoComment baru pada StrategicDirection tertentu dan mengarahkan kembali ke dashboard. |
| [ceo_comment_delete](functions/ceo_comment_delete.md) | View untuk menghapus satu CeoComment dan mengarahkan kembali ke dashboard. |
| [ceo_comment_update](functions/ceo_comment_update.md) | View untuk memperbarui isi satu CeoComment dan mengarahkan kembali ke dashboard. |
| [dashboard](functions/dashboard.md) | View dashboard CEO Direction yang menginisialisasi lifecycle, mempaginasi elemen, serta menghitung total anggaran dan rasio status kesehatan. |
| [gantt_chart](functions/gantt_chart.md) | View yang menyiapkan data jadwal rencana dan progres elemen StrategicDirection untuk dirender sebagai Gantt chart. |
| [reply_create](functions/reply_create.md) | View untuk membuat CommentReply baru terhadap satu CeoComment dan mengarahkan kembali ke dashboard. |
| [reply_delete](functions/reply_delete.md) | View untuk menghapus satu CommentReply dan mengarahkan kembali ke dashboard. |
| [reply_update](functions/reply_update.md) | View untuk memperbarui isi satu CommentReply dan mengarahkan kembali ke dashboard. |

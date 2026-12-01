# project_finance.views

View dashboard anggaran proyek, CRUD `CostItem`, pelacakan milestone mingguan, flame chart WBS, serta sinkronisasi WBS dari ERP.

## Definition

- **Type:** Module
- **Module:** Project Finance
- **Namespace:** `project_finance.views`

## Functions

| Function | Description |
| :--- | :--- |
| [add_workflow_node](functions/add_workflow_node.md) | Endpoint POST JSON untuk menambah atau memperbarui `WorkflowNode` beserta `WorkflowTask`-nya pada workflow milik satu `CostItem`. |
| [cbs_coverage](functions/cbs_coverage.md) | How full the CBS is and how the WBS lines up with it. Admin-only, read-only. |
| [cost_item_create](functions/cost_item_create.md) | View CRUD untuk menambahkan `CostItem` baru ke suatu proyek melalui `CostItemForm`. |
| [cost_item_delete](functions/cost_item_delete.md) | View CRUD untuk menghapus satu `CostItem` dengan konfirmasi serta pengalihan ke `next` atau dashboard proyek. |
| [cost_item_update](functions/cost_item_update.md) | View CRUD untuk menyunting data `CostItem` melalui `CostItemForm` dan kembali ke dashboard proyek. |
| [dashboard](functions/dashboard.md) | View dashboard utama Project Finance yang merender daftar `CostItem`, progresnya, serta data grafik kumulatif `EVMSnapshot`. |
| [delete_workflow_node](functions/delete_workflow_node.md) | Endpoint POST JSON untuk menghapus satu `WorkflowNode` beserta tugasnya sambil mengosongkan referensi pada `CostItem` dan `EVMSnapshot`. |
| [project_reset](functions/project_reset.md) | View POST untuk menyetel ulang seluruh `CostItem` proyek ke 25 item bawaan lewat `seed_project_finance_defaults`. |
| [update_milestone_log](functions/update_milestone_log.md) | Endpoint POST JSON untuk memperbarui `planned_finish` dan `actual_finish` pada `WorkflowTask` serta menyinkronkan `CostItem.actual_step`. |
| [update_workflow_node](functions/update_workflow_node.md) | Endpoint POST JSON untuk menyunting atribut `WorkflowNode` dan tanggal tugasnya lalu mengembalikan daftar milestone terbaru. |
| [wbs_flame](functions/wbs_flame.md) | Flame chart anggaran per WBS: lebar sebanding nominal, bukan durasi. |
| [wbs_sync](functions/wbs_sync.md) | Halaman penarikan WBS dari ERP: tombol, pilihannya, dan keadaan run-nya. |
| [wbs_sync_start](functions/wbs_sync_start.md) | Nyalakan satu run, lalu jawab tanpa menunggunya selesai. |
| [wbs_sync_status](functions/wbs_sync_status.md) | View JSON yang mengembalikan status terkini proses penarikan WBS dari ERP via `erp_run.status_view`. |
| [wbs_temuan_excel](functions/wbs_temuan_excel.md) | Daftar anomali WBS satu proyek sebagai workbook, untuk diserahkan. |
| [weekly_milestones](functions/weekly_milestones.md) | View yang menyusun jadwal milestone mingguan seluruh `CostItem` proyek beserta status `planned`, `completed`, atau `delayed`. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [logger](attributes/logger.md) | Instance logger modul `project_finance.views`. |

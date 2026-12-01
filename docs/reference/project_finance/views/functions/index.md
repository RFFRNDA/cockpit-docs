# Functions (project_finance.views)

| Function | Description |
| :--- | :--- |
| [add_workflow_node](add_workflow_node.md) | Endpoint POST JSON untuk menambah atau memperbarui `WorkflowNode` beserta `WorkflowTask`-nya pada workflow milik satu `CostItem`. |
| [cbs_coverage](cbs_coverage.md) | How full the CBS is and how the WBS lines up with it. Admin-only, read-only. |
| [cost_item_create](cost_item_create.md) | View CRUD untuk menambahkan `CostItem` baru ke suatu proyek melalui `CostItemForm`. |
| [cost_item_delete](cost_item_delete.md) | View CRUD untuk menghapus satu `CostItem` dengan konfirmasi serta pengalihan ke `next` atau dashboard proyek. |
| [cost_item_update](cost_item_update.md) | View CRUD untuk menyunting data `CostItem` melalui `CostItemForm` dan kembali ke dashboard proyek. |
| [dashboard](dashboard.md) | View dashboard utama Project Finance yang merender daftar `CostItem`, progresnya, serta data grafik kumulatif `EVMSnapshot`. |
| [delete_workflow_node](delete_workflow_node.md) | Endpoint POST JSON untuk menghapus satu `WorkflowNode` beserta tugasnya sambil mengosongkan referensi pada `CostItem` dan `EVMSnapshot`. |
| [project_reset](project_reset.md) | View POST untuk menyetel ulang seluruh `CostItem` proyek ke 25 item bawaan lewat `seed_project_finance_defaults`. |
| [update_milestone_log](update_milestone_log.md) | Endpoint POST JSON untuk memperbarui `planned_finish` dan `actual_finish` pada `WorkflowTask` serta menyinkronkan `CostItem.actual_step`. |
| [update_workflow_node](update_workflow_node.md) | Endpoint POST JSON untuk menyunting atribut `WorkflowNode` dan tanggal tugasnya lalu mengembalikan daftar milestone terbaru. |
| [wbs_flame](wbs_flame.md) | Flame chart anggaran per WBS: lebar sebanding nominal, bukan durasi. |
| [wbs_sync](wbs_sync.md) | Halaman penarikan WBS dari ERP: tombol, pilihannya, dan keadaan run-nya. |
| [wbs_sync_start](wbs_sync_start.md) | Nyalakan satu run, lalu jawab tanpa menunggunya selesai. |
| [wbs_sync_status](wbs_sync_status.md) | View JSON yang mengembalikan status terkini proses penarikan WBS dari ERP via `erp_run.status_view`. |
| [wbs_temuan_excel](wbs_temuan_excel.md) | Daftar anomali WBS satu proyek sebagai workbook, untuk diserahkan. |
| [weekly_milestones](weekly_milestones.md) | View yang menyusun jadwal milestone mingguan seluruh `CostItem` proyek beserta status `planned`, `completed`, atau `delayed`. |

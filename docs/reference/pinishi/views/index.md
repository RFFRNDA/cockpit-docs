# pinishi.views

## Definition

- **Type:** Module
- **Module:** Pinishi
- **Namespace:** `pinishi.views`

## Classes

| Class | Description |
| :--- | :--- |
| [AuthorOrModerator](classes/AuthorOrModerator/index.md) | A comment's author edits and deletes it; so does whoever may delete on this tab. |
| [BodCommentDeleteView](classes/BodCommentDeleteView/index.md) | Hapus komentar, pulang ke project tempat komentarnya tampil. |
| [BodCommentUpdateView](classes/BodCommentUpdateView/index.md) | - |
| [BodRequestCreateView](classes/BodRequestCreateView/index.md) | - |
| [BodRequestDeleteView](classes/BodRequestDeleteView/index.md) | - |
| [BodRequestUpdateView](classes/BodRequestUpdateView/index.md) | - |
| [FormIsuTersempit](classes/FormIsuTersempit/index.md) | Menyiapkan form isu dari layar tempat tombolnya ditekan. |
| [MilestoneCashInView](classes/MilestoneCashInView/index.md) | Cash-in plan and actual of one milestone; the first save creates its row. |
| [MilestoneProcessCreateView](classes/MilestoneProcessCreateView/index.md) | - |
| [MilestoneProcessDeleteView](classes/MilestoneProcessDeleteView/index.md) | - |
| [MilestoneProcessUpdateView](classes/MilestoneProcessUpdateView/index.md) | - |
| [MilestoneProcessViewMixin](classes/MilestoneProcessViewMixin/index.md) | A process reaches its project through its milestone, and lands back with that milestone open. |
| [ObstacleCommentDeleteView](classes/ObstacleCommentDeleteView/index.md) | - |
| [ObstacleCommentUpdateView](classes/ObstacleCommentUpdateView/index.md) | - |
| [ObstacleCreateView](classes/ObstacleCreateView/index.md) | - |
| [ObstacleDeleteView](classes/ObstacleDeleteView/index.md) | - |
| [ObstacleUpdateView](classes/ObstacleUpdateView/index.md) | - |
| [PaymentInstallmentCreateView](classes/PaymentInstallmentCreateView/index.md) | - |
| [PaymentInstallmentDeleteView](classes/PaymentInstallmentDeleteView/index.md) | - |
| [PaymentInstallmentUpdateView](classes/PaymentInstallmentUpdateView/index.md) | - |
| [PaymentInstallmentViewMixin](classes/PaymentInstallmentViewMixin/index.md) | - |
| [PaymentTermCreateView](classes/PaymentTermCreateView/index.md) | - |
| [PaymentTermDeleteView](classes/PaymentTermDeleteView/index.md) | - |
| [PaymentTermUpdateView](classes/PaymentTermUpdateView/index.md) | - |
| [ProjectCreateView](classes/ProjectCreateView/index.md) | - |
| [ProjectDeleteView](classes/ProjectDeleteView/index.md) | - |
| [ProjectUpdateView](classes/ProjectUpdateView/index.md) | - |
| [PulangKeProjectIni](classes/PulangKeProjectIni/index.md) | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| [PulangKeProjectTerkait](classes/PulangKeProjectTerkait/index.md) | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| [PurchasingActivityCommentDeleteView](classes/PurchasingActivityCommentDeleteView/index.md) | - |
| [PurchasingActivityCommentUpdateView](classes/PurchasingActivityCommentUpdateView/index.md) | - |
| [PurchasingActivityCreateView](classes/PurchasingActivityCreateView/index.md) | - |
| [PurchasingActivityDeleteView](classes/PurchasingActivityDeleteView/index.md) | - |
| [PurchasingActivityUpdateView](classes/PurchasingActivityUpdateView/index.md) | - |
| [PurchasingPlanCreateView](classes/PurchasingPlanCreateView/index.md) | - |
| [PurchasingPlanDeleteView](classes/PurchasingPlanDeleteView/index.md) | - |
| [PurchasingPlanUpdateView](classes/PurchasingPlanUpdateView/index.md) | - |
| [ShipmentCreateView](classes/ShipmentCreateView/index.md) | - |
| [ShipmentDeleteView](classes/ShipmentDeleteView/index.md) | - |
| [ShipmentUpdateView](classes/ShipmentUpdateView/index.md) | - |
| [TaskRegisterCreateView](classes/TaskRegisterCreateView/index.md) | - |
| [TaskRegisterDeleteView](classes/TaskRegisterDeleteView/index.md) | - |
| [TaskRegisterUpdateView](classes/TaskRegisterUpdateView/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [add_comment](functions/add_comment.md) | A BoD comment on a BoD request; one on an issue has its own route, so each answers to its tab's scope. |
| [add_material_document](functions/add_material_document.md) | Unggah dokumen ke satu batch material, dari drawer di tab Materials. |
| [add_obstacle_bod_comment](functions/add_obstacle_bod_comment.md) | A BoD comment on an issue: the BoD channel of its thread, shown on the issue tracker. |
| [add_obstacle_comment](functions/add_obstacle_comment.md) | - |
| [add_obstacle_document](functions/add_obstacle_document.md) | Upload a document to one issue, from the issue's drawer in the Issues tab. |
| [add_project_discussion_message](functions/add_project_discussion_message.md) | - |
| [add_purchasing_activity_comment](functions/add_purchasing_activity_comment.md) | - |
| [agent_source](functions/agent_source.md) | Tautan sumber di kartu laporan agent: tab, halaman, dan baris yang tepat. |
| [ai_analysis_api](functions/ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [change_log_all_projects](functions/change_log_all_projects.md) | - |
| [dashboard](functions/dashboard.md) | - |
| [delete_document](functions/delete_document.md) | - |
| [delete_material_document](functions/delete_material_document.md) | Hapus dokumen material. Sengaja POST-only, dikonfirmasi lewat `cspConfirm`. |
| [delete_mom_api](functions/delete_mom_api.md) | - |
| [delete_obstacle_document](functions/delete_obstacle_document.md) | - |
| [delete_project_discussion_message](functions/delete_project_discussion_message.md) | - |
| [discussion_context](functions/discussion_context.md) | Potongan terbaru kartu Diskusi berikut jumlah pesan yang tidak ikut. |
| [discussion_done](functions/discussion_done.md) | Jawaban sesudah pesan disimpan. |
| [discussion_etag](functions/discussion_etag.md) | - |
| [issue_tracker](functions/issue_tracker.md) | - |
| [manual](functions/manual.md) | The module manual, with the late and urgency rules in the words the dashboard uses. |
| [milestone_item_add](functions/milestone_item_add.md) | - |
| [milestone_item_delete](functions/milestone_item_delete.md) | - |
| [milestone_item_update](functions/milestone_item_update.md) | Rename or tick one item. The whole item form is posted each time, so `done` is its current state. |
| [milestone_process_status](functions/milestone_process_status.md) | - |
| [mom_detail_api](functions/mom_detail_api.md) | - |
| [nama_pengguna_aktif](functions/nama_pengguna_aktif.md) | Username untuk pemilih sebutan di kotak komentar. |
| [origin_page](functions/origin_page.md) | Halaman asal pengguna kalau ia halaman pinishi milik `project_id`, selain itu None. |
| [own_discussion_message](functions/own_discussion_message.md) | Pesan milik pengguna yang login; milik orang lain dijawab 404. |
| [project_discussion](functions/project_discussion.md) | Isi log kartu Diskusi, dibaca ulang skrip kartunya tiap beberapa detik. |
| [project_mom](functions/project_mom.md) | - |
| [resolve_bod_request](functions/resolve_bod_request.md) | - |
| [resolve_obstacle](functions/resolve_obstacle.md) | - |
| [save_mom_api](functions/save_mom_api.md) | - |
| [sees_all_projects_history](functions/sees_all_projects_history.md) | - |
| [task_no_check](functions/task_no_check.md) | Cek apakah nomor task sudah dipakai pada project tujuan. |
| [update_project_discussion_message](functions/update_project_discussion_message.md) | - |
| [urgent_chunk](functions/urgent_chunk.md) | One slice of the Overview's urgent-material list, plus where the next one starts. |
| [urgent_materials_chunk](functions/urgent_materials_chunk.md) | Next items for the urgent-material list's infinite scroll on the Overview. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DISCUSSION_LIMIT](attributes/DISCUSSION_LIMIT.md) | - |
| [logger](attributes/logger.md) | - |
| [ORIGIN_PAGES](attributes/ORIGIN_PAGES.md) | - |
| [URGENT_CHUNK_SIZE](attributes/URGENT_CHUNK_SIZE.md) | - |

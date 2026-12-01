# marketing.views

## Definition

- **Type:** Module
- **Module:** Marketing
- **Namespace:** `marketing.views`

## Classes

| Class | Description |
| :--- | :--- |
| [BodCommentDeleteView](classes/BodCommentDeleteView/index.md) | Hapus komentar, pulang ke project tempat komentarnya tampil. |
| [BodRequestCreateView](classes/BodRequestCreateView/index.md) | - |
| [BodRequestDeleteView](classes/BodRequestDeleteView/index.md) | - |
| [BodRequestUpdateView](classes/BodRequestUpdateView/index.md) | - |
| [DiskusiPenulisSaja](classes/DiskusiPenulisSaja/index.md) | Ubah/hapus hanya untuk penulisnya; pesan orang lain dijawab 404. |
| [ObstacleCommentDeleteView](classes/ObstacleCommentDeleteView/index.md) | - |
| [ObstacleCommentPenulisSaja](classes/ObstacleCommentPenulisSaja/index.md) | Ubah/hapus hanya untuk penulisnya, dan pulang ke panel isunya di dashboard. |
| [ObstacleCommentUpdateView](classes/ObstacleCommentUpdateView/index.md) | - |
| [ObstacleCreateView](classes/ObstacleCreateView/index.md) | - |
| [ObstacleDeleteView](classes/ObstacleDeleteView/index.md) | - |
| [ObstacleUpdateView](classes/ObstacleUpdateView/index.md) | - |
| [ProjectCreateView](classes/ProjectCreateView/index.md) | - |
| [ProjectDeleteView](classes/ProjectDeleteView/index.md) | - |
| [ProjectDiscussionMessageDeleteView](classes/ProjectDiscussionMessageDeleteView/index.md) | - |
| [ProjectDiscussionMessageUpdateView](classes/ProjectDiscussionMessageUpdateView/index.md) | - |
| [ProjectUpdateView](classes/ProjectUpdateView/index.md) | - |
| [PulangKeProjectIni](classes/PulangKeProjectIni/index.md) | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| [PulangKeProjectTerkait](classes/PulangKeProjectTerkait/index.md) | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| [PurchasingPlanCreateView](classes/PurchasingPlanCreateView/index.md) | - |
| [PurchasingPlanDeleteView](classes/PurchasingPlanDeleteView/index.md) | - |
| [PurchasingPlanUpdateView](classes/PurchasingPlanUpdateView/index.md) | - |
| [TaskRegisterCreateView](classes/TaskRegisterCreateView/index.md) | - |
| [TaskRegisterDeleteView](classes/TaskRegisterDeleteView/index.md) | - |
| [TaskRegisterUpdateView](classes/TaskRegisterUpdateView/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [add_comment](functions/add_comment.md) | A BoD comment on exactly one parent: an issue (BoD channel of its thread) or a request. |
| [add_obstacle_comment](functions/add_obstacle_comment.md) | - |
| [add_project_discussion_message](functions/add_project_discussion_message.md) | - |
| [agent_source](functions/agent_source.md) | Tautan sumber di kartu AI Insights: tab, halaman, dan baris yang tepat, dihitung saat diklik (lihat `insights.source_location`). |
| [ai_analysis_api](functions/ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [dashboard](functions/dashboard.md) | - |
| [delete_mom_api](functions/delete_mom_api.md) | - |
| [discussion_context](functions/discussion_context.md) | 50 pesan terbaru (terbaru dulu; template membaliknya lewat `flex-col-reverse` supaya area gulir terbuka di pesan terbaru), plus jumlah yang tidak ikut. |
| [doc_return](functions/doc_return.md) | - |
| [doc_return_url](functions/doc_return_url.md) | Alamat tujuan sesudah aksi dokumen: tab dashboard asal kalau dikirim, halaman dokumen kalau tidak. |
| [document_comment_delete](functions/document_comment_delete.md) | - |
| [document_delete](functions/document_delete.md) | - |
| [document_list](functions/document_list.md) | - |
| [document_update_summary](functions/document_update_summary.md) | - |
| [documents_context](functions/documents_context.md) | Isi daftar dokumen, dipakai halaman dokumen dan tab Documents dashboard. |
| [flow_step_docs](functions/flow_step_docs.md) | Ringkasan tiap langkah flow dari task Schedule dan dokumennya, untuk tab Flow Pra-Kontrak. |
| [issue_tracker](functions/issue_tracker.md) | - |
| [mom_detail_api](functions/mom_detail_api.md) | - |
| [project_mom](functions/project_mom.md) | - |
| [resolve_bod_request](functions/resolve_bod_request.md) | - |
| [resolve_obstacle](functions/resolve_obstacle.md) | - |
| [save_mom_api](functions/save_mom_api.md) | - |
| [task_mark_done](functions/task_mark_done.md) | Tandai task selesai hari ini tanpa membuka form; aktual mulai ikut terisi kalau kosong. |
| [task_seed](functions/task_seed.md) | Isi proyek yang belum punya task dengan task contoh, supaya bentuk flow bisa dinilai. |
| [url_diskusi](functions/url_diskusi.md) | - |
| [url_panel_isu](functions/url_panel_isu.md) | Panel Detail & Diskusi isu di dashboard; panelnya terbuka lewat `:target`. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DASHBOARD_TABS](attributes/DASHBOARD_TABS.md) | - |
| [DISCUSSION_LIMIT](attributes/DISCUSSION_LIMIT.md) | - |
| [DOC_RETURN_TABS](attributes/DOC_RETURN_TABS.md) | - |
| [logger](attributes/logger.md) | - |

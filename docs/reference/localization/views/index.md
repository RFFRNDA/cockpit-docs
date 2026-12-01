# localization.views

View dashboard, issue tracker, manajemen dokumen, MoM, analisis AI, notifikasi Telegram, dan CRUD berbasis kelas untuk aplikasi Localization.

## Definition

- **Type:** Module
- **Module:** Localization
- **Namespace:** `localization.views`

## Classes

| Class | Description |
| :--- | :--- |
| [BodCommentDeleteView](classes/BodCommentDeleteView/index.md) | Delete a comment, back to the page its row form was on, else its project. |
| [BodRequestCreateView](classes/BodRequestCreateView/index.md) | View berbasis kelas untuk membuat permintaan BoD baru (`BodRequest`) di Localization. |
| [BodRequestDeleteView](classes/BodRequestDeleteView/index.md) | View berbasis kelas untuk menghapus `BodRequest`. |
| [BodRequestUpdateView](classes/BodRequestUpdateView/index.md) | View berbasis kelas untuk mengubah `BodRequest`. |
| [ObstacleCreateView](classes/ObstacleCreateView/index.md) | View berbasis kelas untuk mencatat kendala (`Obstacle`) baru di Localization. |
| [ObstacleDeleteView](classes/ObstacleDeleteView/index.md) | View berbasis kelas untuk menghapus `Obstacle`. |
| [ObstacleUpdateView](classes/ObstacleUpdateView/index.md) | View berbasis kelas untuk mengubah `Obstacle`. |
| [ProjectCreateView](classes/ProjectCreateView/index.md) | View berbasis kelas untuk membuat proyek baru (`Project`) di Localization. |
| [ProjectDeleteView](classes/ProjectDeleteView/index.md) | View berbasis kelas untuk menghapus `Project` di Localization. |
| [ProjectUpdateView](classes/ProjectUpdateView/index.md) | View berbasis kelas untuk mengubah data `Project` di Localization. |
| [PulangKeProjectIni](classes/PulangKeProjectIni/index.md) | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| [PulangKeProjectTerkait](classes/PulangKeProjectTerkait/index.md) | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| [PurchasingPlanCreateView](classes/PurchasingPlanCreateView/index.md) | View berbasis kelas untuk membuat rencana pengadaan (`PurchasingPlan`) baru di Localization. |
| [PurchasingPlanDeleteView](classes/PurchasingPlanDeleteView/index.md) | View berbasis kelas untuk menghapus `PurchasingPlan`. |
| [PurchasingPlanUpdateView](classes/PurchasingPlanUpdateView/index.md) | View berbasis kelas untuk mengubah data `PurchasingPlan`. |
| [TaskRegisterCreateView](classes/TaskRegisterCreateView/index.md) | View berbasis kelas untuk membuat baris `TaskRegister` baru di Localization. |
| [TaskRegisterDeleteView](classes/TaskRegisterDeleteView/index.md) | View berbasis kelas untuk menghapus baris `TaskRegister`. |
| [TaskRegisterUpdateView](classes/TaskRegisterUpdateView/index.md) | View berbasis kelas untuk mengubah baris `TaskRegister`. |

## Functions

| Function | Description |
| :--- | :--- |
| [add_comment](functions/add_comment.md) | A BoD comment on exactly one parent; a post naming both or neither is refused (400). |
| [ai_analysis_api](functions/ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [ai_reports_log](functions/ai_reports_log.md) | View to list all generated SupervisorReport and ProjectAiReport history. |
| [dashboard](functions/dashboard.md) | View utama dashboard proyek Localization yang memuat task register, purchasing plan, obstacle dengan pencarian/filter PIC, dan permintaan BoD. |
| [delete_mom_api](functions/delete_mom_api.md) | Endpoint API POST untuk menghapus `MoM` berdasarkan `mom_id` dan mengembalikan respons JSON. |
| [document_comment_delete](functions/document_comment_delete.md) | View POST untuk menghapus `DocumentComment` dan mengembalikan respons ke halaman daftar dokumen proyek atau global. |
| [document_delete](functions/document_delete.md) | View POST untuk menghapus `RelatedDocument` dan mengembalikan respons ke halaman daftar dokumen. |
| [document_list](functions/document_list.md) | View daftar dokumen Localization dengan pencarian, filter jenis, paginasi, serta penanganan form tambah dokumen dan komentar dokumen. |
| [document_update_summary](functions/document_update_summary.md) | View untuk memperbarui `summary` milik sebuah `RelatedDocument` pada permintaan POST. |
| [handle_telegram_update](functions/handle_telegram_update.md) | Processes a single Telegram update (message or callback_query). |
| [issue_tracker](functions/issue_tracker.md) | View pelacak isu Localization yang menampilkan daftar aktif dan terselesaikan dari `Obstacle` dan `BodRequest` beserta pencarian, filter, dan paginasi. |
| [mom_detail_api](functions/mom_detail_api.md) | Endpoint API GET yang mengembalikan detail `MoM` beserta seluruh butir `MoMAgenda` dalam format JSON. |
| [project_mom](functions/project_mom.md) | View halaman MoM proyek Localization dengan pencarian, filter format dokumen, dan penanganan unggah `RelatedDocument`. |
| [resolve_bod_request](functions/resolve_bod_request.md) | View POST untuk menandai `BodRequest` sebagai selesai (`is_resolved=True`) lalu mengarahkan kembali ke dashboard proyek terkait. |
| [resolve_obstacle](functions/resolve_obstacle.md) | View POST untuk menandai `Obstacle` sebagai selesai (`is_resolved=True`) lalu mengarahkan kembali ke dashboard proyek terkait. |
| [save_mom_api](functions/save_mom_api.md) | Endpoint API POST untuk menyimpan atau memperbarui `MoM` beserta daftar `MoMAgenda` secara massal dan mengembalikan JSON. |
| [send_project_report_to_telegram](functions/send_project_report_to_telegram.md) | Endpoint API POST terautentikasi untuk memformat dan mengirim `ProjectAiReport` ke chat Telegram proyek terkait. |
| [send_supervisor_report_to_telegram](functions/send_supervisor_report_to_telegram.md) | Endpoint API POST terautentikasi untuk memformat dan mengirim `SupervisorReport` ke chat Telegram konfigurasi settings. |
| [supervisor_analysis_api](functions/supervisor_analysis_api.md) | API endpoint to run Supervisor AI analysis over a specific date range or preset period (weekly/monthly). |
| [telegram_webhook](functions/telegram_webhook.md) | Endpoint webhook POST bebas CSRF yang menerima payload JSON Telegram dan memanggil `handle_telegram_update` dengan menyerap error agar selalu mengembalikan status 200. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [logger](attributes/logger.md) | Instance logger modul Python untuk mencatat log kesalahan pada `localization.views`. |

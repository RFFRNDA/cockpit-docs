# Functions (localization.views)

| Function | Description |
| :--- | :--- |
| [add_comment](add_comment.md) | A BoD comment on exactly one parent; a post naming both or neither is refused (400). |
| [ai_analysis_api](ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [ai_reports_log](ai_reports_log.md) | View to list all generated SupervisorReport and ProjectAiReport history. |
| [dashboard](dashboard.md) | View utama dashboard proyek Localization yang memuat task register, purchasing plan, obstacle dengan pencarian/filter PIC, dan permintaan BoD. |
| [delete_mom_api](delete_mom_api.md) | Endpoint API POST untuk menghapus `MoM` berdasarkan `mom_id` dan mengembalikan respons JSON. |
| [document_comment_delete](document_comment_delete.md) | View POST untuk menghapus `DocumentComment` dan mengembalikan respons ke halaman daftar dokumen proyek atau global. |
| [document_delete](document_delete.md) | View POST untuk menghapus `RelatedDocument` dan mengembalikan respons ke halaman daftar dokumen. |
| [document_list](document_list.md) | View daftar dokumen Localization dengan pencarian, filter jenis, paginasi, serta penanganan form tambah dokumen dan komentar dokumen. |
| [document_update_summary](document_update_summary.md) | View untuk memperbarui `summary` milik sebuah `RelatedDocument` pada permintaan POST. |
| [handle_telegram_update](handle_telegram_update.md) | Processes a single Telegram update (message or callback_query). |
| [issue_tracker](issue_tracker.md) | View pelacak isu Localization yang menampilkan daftar aktif dan terselesaikan dari `Obstacle` dan `BodRequest` beserta pencarian, filter, dan paginasi. |
| [mom_detail_api](mom_detail_api.md) | Endpoint API GET yang mengembalikan detail `MoM` beserta seluruh butir `MoMAgenda` dalam format JSON. |
| [project_mom](project_mom.md) | View halaman MoM proyek Localization dengan pencarian, filter format dokumen, dan penanganan unggah `RelatedDocument`. |
| [resolve_bod_request](resolve_bod_request.md) | View POST untuk menandai `BodRequest` sebagai selesai (`is_resolved=True`) lalu mengarahkan kembali ke dashboard proyek terkait. |
| [resolve_obstacle](resolve_obstacle.md) | View POST untuk menandai `Obstacle` sebagai selesai (`is_resolved=True`) lalu mengarahkan kembali ke dashboard proyek terkait. |
| [save_mom_api](save_mom_api.md) | Endpoint API POST untuk menyimpan atau memperbarui `MoM` beserta daftar `MoMAgenda` secara massal dan mengembalikan JSON. |
| [send_project_report_to_telegram](send_project_report_to_telegram.md) | Endpoint API POST terautentikasi untuk memformat dan mengirim `ProjectAiReport` ke chat Telegram proyek terkait. |
| [send_supervisor_report_to_telegram](send_supervisor_report_to_telegram.md) | Endpoint API POST terautentikasi untuk memformat dan mengirim `SupervisorReport` ke chat Telegram konfigurasi settings. |
| [supervisor_analysis_api](supervisor_analysis_api.md) | API endpoint to run Supervisor AI analysis over a specific date range or preset period (weekly/monthly). |
| [telegram_webhook](telegram_webhook.md) | Endpoint webhook POST bebas CSRF yang menerima payload JSON Telegram dan memanggil `handle_telegram_update` dengan menyerap error agar selalu mengembalikan status 200. |

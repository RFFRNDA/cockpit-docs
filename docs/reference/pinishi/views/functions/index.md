# Functions (pinishi.views)

| Function | Description |
| :--- | :--- |
| [add_comment](add_comment.md) | A BoD comment on a BoD request; one on an issue has its own route, so each answers to its tab's scope. |
| [add_material_document](add_material_document.md) | Unggah dokumen ke satu batch material, dari drawer di tab Materials. |
| [add_obstacle_bod_comment](add_obstacle_bod_comment.md) | A BoD comment on an issue: the BoD channel of its thread, shown on the issue tracker. |
| [add_obstacle_comment](add_obstacle_comment.md) | View POST untuk menambahkan komentar tim (`Channel.TEAM`) pada sebuah `Obstacle` lalu kembali ke drawer isu. |
| [add_obstacle_document](add_obstacle_document.md) | Upload a document to one issue, from the issue's drawer in the Issues tab. |
| [add_project_discussion_message](add_project_discussion_message.md) | View POST untuk mengirim pesan baru ke kartu Diskusi proyek dan mengembalikan respons melalui `discussion_done`. |
| [add_purchasing_activity_comment](add_purchasing_activity_comment.md) | View POST untuk menyimpan komentar baru pada sebuah `PurchasingActivity` lalu mengarahkan kembali ke tab Materials. |
| [agent_source](agent_source.md) | Tautan sumber di kartu laporan agent: tab, halaman, dan baris yang tepat. |
| [ai_analysis_api](ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [change_log_all_projects](change_log_all_projects.md) | View halaman riwayat perubahan lintas seluruh proyek yang menolak akses dengan `PermissionDenied` bila pengguna tidak berizin. |
| [dashboard](dashboard.md) | View utama dashboard proyek Pinishi yang mengarahkan ke proyek pertama jika `project_id` kosong serta menyiapkan tab, filter, paginasi, jadwal, material, kendala, BoD, dokumen, S-curve, dan analisis AI. |
| [delete_document](delete_document.md) | View POST untuk menghapus `RelatedDocument` pada halaman MoM dan menampilkan pesan konfirmasi. |
| [delete_material_document](delete_material_document.md) | Hapus dokumen material. Sengaja POST-only, dikonfirmasi lewat `cspConfirm`. |
| [delete_mom_api](delete_mom_api.md) | Endpoint API POST untuk menghapus data `MoM` berdasarkan `mom_id` dan mengembalikan respons JSON. |
| [delete_obstacle_document](delete_obstacle_document.md) | View POST untuk menghapus `ObstacleDocument` dan mengarahkan kembali ke tab Documents atau drawer isu asal. |
| [delete_project_discussion_message](delete_project_discussion_message.md) | View POST untuk menghapus pesan diskusi milik pengguna sendiri lalu mengembalikan respons `discussion_done`. |
| [discussion_context](discussion_context.md) | Potongan terbaru kartu Diskusi berikut jumlah pesan yang tidak ikut. |
| [discussion_done](discussion_done.md) | Jawaban sesudah pesan disimpan. |
| [discussion_etag](discussion_etag.md) | Fungsi penghasil nilai ETag untuk endpoint log diskusi berdasarkan versi template, tanggal lokal, ID pengguna, jumlah pesan, ID terakhir, dan waktu sunting terbaru. |
| [issue_tracker](issue_tracker.md) | View pelacak isu Pinishi yang menampilkan daftar aktif dan terselesaikan dari `Obstacle` dan `BodRequest` beserta pencarian, filter, dan paginasi. |
| [manual](manual.md) | The module manual, with the late and urgency rules in the words the dashboard uses. |
| [milestone_item_add](milestone_item_add.md) | View POST untuk menambahkan `MilestoneProcessItem` (`DETAIL` atau `APPROVAL`) pada suatu `MilestoneProcess` dan memperbarui tab Milestones. |
| [milestone_item_delete](milestone_item_delete.md) | View POST untuk menghapus satu `MilestoneProcessItem` dan memperbarui tampilan tab Milestones. |
| [milestone_item_update](milestone_item_update.md) | Rename or tick one item. The whole item form is posted each time, so `done` is its current state. |
| [milestone_process_status](milestone_process_status.md) | View POST untuk memperbarui `status` sebuah `MilestoneProcess` dan merender ulang respons tab Milestones. |
| [mom_detail_api](mom_detail_api.md) | Endpoint API GET yang mengembalikan detail lengkap `MoM` beserta daftar `MoMAgenda` dalam format JSON. |
| [nama_pengguna_aktif](nama_pengguna_aktif.md) | Username untuk pemilih sebutan di kotak komentar. |
| [origin_page](origin_page.md) | Halaman asal pengguna kalau ia halaman pinishi milik `project_id`, selain itu None. |
| [own_discussion_message](own_discussion_message.md) | Pesan milik pengguna yang login; milik orang lain dijawab 404. |
| [project_discussion](project_discussion.md) | Isi log kartu Diskusi, dibaca ulang skrip kartunya tiap beberapa detik. |
| [project_mom](project_mom.md) | View halaman MoM proyek yang menampilkan, mencari, menyaring format dokumen, serta menangani unggah `RelatedDocument` baru. |
| [resolve_bod_request](resolve_bod_request.md) | View POST untuk menandai sebuah `BodRequest` sebagai selesai (`is_resolved=True`) lalu kembali ke halaman asal atau tab approvals. |
| [resolve_obstacle](resolve_obstacle.md) | View POST untuk menandai sebuah `Obstacle` sebagai selesai (`is_resolved=True`) lalu kembali ke halaman asal atau tab issues. |
| [save_mom_api](save_mom_api.md) | Endpoint API POST untuk membuat atau memperbarui `MoM` beserta seluruh butir `MoMAgenda` terkait dalam format JSON. |
| [sees_all_projects_history](sees_all_projects_history.md) | Memeriksa apakah pengguna terautentikasi memiliki izin melihat riwayat perubahan seluruh proyek (`rbac.HISTORY`). |
| [task_no_check](task_no_check.md) | Cek apakah nomor task sudah dipakai pada project tujuan. |
| [update_project_discussion_message](update_project_discussion_message.md) | View POST untuk memperbarui teks pesan diskusi milik pengguna sendiri, mencatat `edited_at`, dan mengembalikan status `discussion_done`. |
| [urgent_chunk](urgent_chunk.md) | One slice of the Overview's urgent-material list, plus where the next one starts. |
| [urgent_materials_chunk](urgent_materials_chunk.md) | Next items for the urgent-material list's infinite scroll on the Overview. |

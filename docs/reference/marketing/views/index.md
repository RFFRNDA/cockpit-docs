# marketing.views

Menyediakan view dashboard, issue tracker, manajemen dokumen, MoM, diskusi proyek, endpoint API AI, serta view CRUD untuk entitas modul Marketing.

## Definition

- **Type:** Module
- **Module:** Marketing
- **Namespace:** `marketing.views`

## Classes

| Class | Description |
| :--- | :--- |
| [BodCommentDeleteView](classes/BodCommentDeleteView/index.md) | Hapus komentar, pulang ke project tempat komentarnya tampil. |
| [BodRequestCreateView](classes/BodRequestCreateView/index.md) | View CRUD berbasis CreateView untuk membuat BodRequest baru dan kembali ke tab approvals proyek. |
| [BodRequestDeleteView](classes/BodRequestDeleteView/index.md) | View CRUD berbasis DeleteView untuk menghapus BodRequest dan kembali ke tab approvals proyek. |
| [BodRequestUpdateView](classes/BodRequestUpdateView/index.md) | View CRUD berbasis UpdateView untuk mengubah BodRequest dan kembali ke tab approvals proyek. |
| [DiskusiPenulisSaja](classes/DiskusiPenulisSaja/index.md) | Ubah/hapus hanya untuk penulisnya; pesan orang lain dijawab 404. |
| [ObstacleCommentDeleteView](classes/ObstacleCommentDeleteView/index.md) | View berbasis DeleteView dan ObstacleCommentPenulisSaja untuk menghapus komentar diskusi kendala milik penulis sendiri. |
| [ObstacleCommentPenulisSaja](classes/ObstacleCommentPenulisSaja/index.md) | Ubah/hapus hanya untuk penulisnya, dan pulang ke panel isunya di dashboard. |
| [ObstacleCommentUpdateView](classes/ObstacleCommentUpdateView/index.md) | View berbasis UpdateView dan ObstacleCommentPenulisSaja untuk menyunting komentar diskusi kendala milik penulis sendiri. |
| [ObstacleCreateView](classes/ObstacleCreateView/index.md) | View CRUD berbasis CreateView untuk menambahkan Obstacle baru dan kembali ke tab issues proyek. |
| [ObstacleDeleteView](classes/ObstacleDeleteView/index.md) | View CRUD berbasis DeleteView untuk menghapus Obstacle dan kembali ke tab issues proyek. |
| [ObstacleUpdateView](classes/ObstacleUpdateView/index.md) | View CRUD berbasis UpdateView untuk memperbarui Obstacle dan kembali ke tab issues proyek. |
| [ProjectCreateView](classes/ProjectCreateView/index.md) | View CRUD berbasis CreateView untuk membuat Project baru dan mengarahkan ke dashboard proyek tersebut. |
| [ProjectDeleteView](classes/ProjectDeleteView/index.md) | View CRUD berbasis DeleteView untuk menghapus Project dan kembali ke halaman dashboard modul Marketing. |
| [ProjectDiscussionMessageDeleteView](classes/ProjectDiscussionMessageDeleteView/index.md) | View berbasis DeleteView dan DiskusiPenulisSaja untuk menghapus pesan diskusi proyek milik penulis sendiri. |
| [ProjectDiscussionMessageUpdateView](classes/ProjectDiscussionMessageUpdateView/index.md) | View berbasis UpdateView dan DiskusiPenulisSaja untuk menyunting pesan diskusi proyek milik penulis sendiri. |
| [ProjectUpdateView](classes/ProjectUpdateView/index.md) | View CRUD berbasis UpdateView untuk memperbarui Project dan kembali ke dashboard proyek tersebut. |
| [PulangKeProjectIni](classes/PulangKeProjectIni/index.md) | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| [PulangKeProjectTerkait](classes/PulangKeProjectTerkait/index.md) | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| [PurchasingPlanCreateView](classes/PurchasingPlanCreateView/index.md) | View CRUD berbasis CreateView untuk menambahkan PurchasingPlan baru pada proyek Marketing. |
| [PurchasingPlanDeleteView](classes/PurchasingPlanDeleteView/index.md) | View CRUD berbasis DeleteView untuk menghapus PurchasingPlan dan kembali ke dashboard proyek terkait. |
| [PurchasingPlanUpdateView](classes/PurchasingPlanUpdateView/index.md) | View CRUD berbasis UpdateView untuk memperbarui PurchasingPlan pada proyek Marketing. |
| [TaskRegisterCreateView](classes/TaskRegisterCreateView/index.md) | View CRUD berbasis CreateView untuk membuat TaskRegister baru dan kembali ke tab schedule proyek. |
| [TaskRegisterDeleteView](classes/TaskRegisterDeleteView/index.md) | View CRUD berbasis DeleteView untuk menghapus TaskRegister dan kembali ke tab schedule proyek. |
| [TaskRegisterUpdateView](classes/TaskRegisterUpdateView/index.md) | View CRUD berbasis UpdateView untuk memperbarui TaskRegister dan kembali ke tab schedule proyek. |

## Functions

| Function | Description |
| :--- | :--- |
| [add_comment](functions/add_comment.md) | A BoD comment on exactly one parent: an issue (BoD channel of its thread) or a request. |
| [add_obstacle_comment](functions/add_obstacle_comment.md) | Menyimpan komentar diskusi tim (channel TEAM) pada sebuah Obstacle via POST dan mengarahkan kembali ke panel isu terkait atau dashboard. |
| [add_project_discussion_message](functions/add_project_discussion_message.md) | Menyimpan pesan diskusi baru pada ProjectDiscussionMessage via POST jika tidak kosong dan mengarahkan kembali ke bagian diskusi proyek. |
| [agent_source](functions/agent_source.md) | Tautan sumber di kartu AI Insights: tab, halaman, dan baris yang tepat, dihitung saat diklik (lihat `insights.source_location`). |
| [ai_analysis_api](functions/ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [dashboard](functions/dashboard.md) | Menampilkan dashboard proyek Marketing beserta tab Flow Pra-Kontrak, AI Insights, Schedule, Documents, Obstacles, dan Request BoD. |
| [delete_mom_api](functions/delete_mom_api.md) | Endpoint API berbasis POST untuk menghapus satu entri MoM beserta agenda terkait dan mengembalikan JSON status. |
| [discussion_context](functions/discussion_context.md) | 50 pesan terbaru (terbaru dulu; template membaliknya lewat `flex-col-reverse` supaya area gulir terbuka di pesan terbaru), plus jumlah yang tidak ikut. |
| [doc_return](functions/doc_return.md) | Mengembalikan respons in-place atau redirect ke alamat tujuan sesudah aksi dokumen melalui posted_next atau doc_return_url. |
| [doc_return_url](functions/doc_return_url.md) | Alamat tujuan sesudah aksi dokumen: tab dashboard asal kalau dikirim, halaman dokumen kalau tidak. |
| [document_comment_delete](functions/document_comment_delete.md) | Menghapus satu DocumentComment via POST dan mengembalikan respons pulang ke halaman dokumen atau tab dashboard asal. |
| [document_delete](functions/document_delete.md) | Menghapus satu RelatedDocument via POST dan mengembalikan respons pulang ke halaman dokumen atau tab dashboard asal. |
| [document_list](functions/document_list.md) | Menampilkan daftar dokumen proyek dengan filter serta memproses POST untuk menambah komentar dokumen atau mengunggah dokumen baru. |
| [document_update_summary](functions/document_update_summary.md) | Memperbarui teks ringkasan (summary) pada RelatedDocument saat menerima POST dan kembali ke asal aksi dokumen. |
| [documents_context](functions/documents_context.md) | Isi daftar dokumen, dipakai halaman dokumen dan tab Documents dashboard. |
| [flow_step_docs](functions/flow_step_docs.md) | Ringkasan tiap langkah flow dari task Schedule dan dokumennya, untuk tab Flow Pra-Kontrak. |
| [issue_tracker](functions/issue_tracker.md) | Menampilkan halaman pelacakan kendala terbuka, permintaan BoD, dan daftar item terselesaikan per proyek lengkap dengan pencarian, filter, dan paginasi. |
| [mom_detail_api](functions/mom_detail_api.md) | Endpoint API JSON yang mengembalikan detail satu MoM beserta seluruh daftar agenda 5W1H miliknya. |
| [project_mom](functions/project_mom.md) | Menampilkan halaman MoM dan dokumen proyek dengan pencarian serta filter format file, sekaligus memproses unggah dokumen via POST. |
| [resolve_bod_request](functions/resolve_bod_request.md) | Menandai BodRequest sebagai selesai (is_resolved=True) via POST dan mengarahkan ke tab approvals proyek atau dashboard. |
| [resolve_obstacle](functions/resolve_obstacle.md) | Menandai Obstacle sebagai selesai (is_resolved=True) via POST dan mengarahkan ke tab issues proyek atau dashboard. |
| [save_mom_api](functions/save_mom_api.md) | Endpoint API berbasis POST untuk membuat atau memperbarui MoM beserta daftar agenda MoMAgenda terkait dalam format JSON. |
| [task_mark_done](functions/task_mark_done.md) | Tandai task selesai hari ini tanpa membuka form; aktual mulai ikut terisi kalau kosong. |
| [task_seed](functions/task_seed.md) | Isi proyek yang belum punya task dengan task contoh, supaya bentuk flow bisa dinilai. |
| [url_diskusi](functions/url_diskusi.md) | Merakit URL dashboard proyek dengan fragmen #discussion untuk bagian diskusi tim. |
| [url_panel_isu](functions/url_panel_isu.md) | Panel Detail & Diskusi isu di dashboard; panelnya terbuka lewat `:target`. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DASHBOARD_TABS](attributes/DASHBOARD_TABS.md) | Daftar tuple kunci dan label tab pada halaman dashboard modul Marketing. |
| [DISCUSSION_LIMIT](attributes/DISCUSSION_LIMIT.md) | Batas maksimum 50 pesan diskusi proyek terbaru yang dimuat oleh discussion_context. |
| [DOC_RETURN_TABS](attributes/DOC_RETURN_TABS.md) | Tuple nama tab dashboard ('documents', 'flow') yang diizinkan sebagai tujuan pulang sesudah aksi dokumen. |
| [logger](attributes/logger.md) | Logger modul untuk pencatatan aktivitas pada views modul Marketing. |

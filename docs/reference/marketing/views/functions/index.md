# Functions (marketing.views)

| Function | Description |
| :--- | :--- |
| [add_comment](add_comment.md) | A BoD comment on exactly one parent: an issue (BoD channel of its thread) or a request. |
| [add_obstacle_comment](add_obstacle_comment.md) | Menyimpan komentar diskusi tim (channel TEAM) pada sebuah Obstacle via POST dan mengarahkan kembali ke panel isu terkait atau dashboard. |
| [add_project_discussion_message](add_project_discussion_message.md) | Menyimpan pesan diskusi baru pada ProjectDiscussionMessage via POST jika tidak kosong dan mengarahkan kembali ke bagian diskusi proyek. |
| [agent_source](agent_source.md) | Tautan sumber di kartu AI Insights: tab, halaman, dan baris yang tepat, dihitung saat diklik (lihat `insights.source_location`). |
| [ai_analysis_api](ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [dashboard](dashboard.md) | Menampilkan dashboard proyek Marketing beserta tab Flow Pra-Kontrak, AI Insights, Schedule, Documents, Obstacles, dan Request BoD. |
| [delete_mom_api](delete_mom_api.md) | Endpoint API berbasis POST untuk menghapus satu entri MoM beserta agenda terkait dan mengembalikan JSON status. |
| [discussion_context](discussion_context.md) | 50 pesan terbaru (terbaru dulu; template membaliknya lewat `flex-col-reverse` supaya area gulir terbuka di pesan terbaru), plus jumlah yang tidak ikut. |
| [doc_return](doc_return.md) | Mengembalikan respons in-place atau redirect ke alamat tujuan sesudah aksi dokumen melalui posted_next atau doc_return_url. |
| [doc_return_url](doc_return_url.md) | Alamat tujuan sesudah aksi dokumen: tab dashboard asal kalau dikirim, halaman dokumen kalau tidak. |
| [document_comment_delete](document_comment_delete.md) | Menghapus satu DocumentComment via POST dan mengembalikan respons pulang ke halaman dokumen atau tab dashboard asal. |
| [document_delete](document_delete.md) | Menghapus satu RelatedDocument via POST dan mengembalikan respons pulang ke halaman dokumen atau tab dashboard asal. |
| [document_list](document_list.md) | Menampilkan daftar dokumen proyek dengan filter serta memproses POST untuk menambah komentar dokumen atau mengunggah dokumen baru. |
| [document_update_summary](document_update_summary.md) | Memperbarui teks ringkasan (summary) pada RelatedDocument saat menerima POST dan kembali ke asal aksi dokumen. |
| [documents_context](documents_context.md) | Isi daftar dokumen, dipakai halaman dokumen dan tab Documents dashboard. |
| [flow_step_docs](flow_step_docs.md) | Ringkasan tiap langkah flow dari task Schedule dan dokumennya, untuk tab Flow Pra-Kontrak. |
| [issue_tracker](issue_tracker.md) | Menampilkan halaman pelacakan kendala terbuka, permintaan BoD, dan daftar item terselesaikan per proyek lengkap dengan pencarian, filter, dan paginasi. |
| [mom_detail_api](mom_detail_api.md) | Endpoint API JSON yang mengembalikan detail satu MoM beserta seluruh daftar agenda 5W1H miliknya. |
| [project_mom](project_mom.md) | Menampilkan halaman MoM dan dokumen proyek dengan pencarian serta filter format file, sekaligus memproses unggah dokumen via POST. |
| [resolve_bod_request](resolve_bod_request.md) | Menandai BodRequest sebagai selesai (is_resolved=True) via POST dan mengarahkan ke tab approvals proyek atau dashboard. |
| [resolve_obstacle](resolve_obstacle.md) | Menandai Obstacle sebagai selesai (is_resolved=True) via POST dan mengarahkan ke tab issues proyek atau dashboard. |
| [save_mom_api](save_mom_api.md) | Endpoint API berbasis POST untuk membuat atau memperbarui MoM beserta daftar agenda MoMAgenda terkait dalam format JSON. |
| [task_mark_done](task_mark_done.md) | Tandai task selesai hari ini tanpa membuka form; aktual mulai ikut terisi kalau kosong. |
| [task_seed](task_seed.md) | Isi proyek yang belum punya task dengan task contoh, supaya bentuk flow bisa dinilai. |
| [url_diskusi](url_diskusi.md) | Merakit URL dashboard proyek dengan fragmen #discussion untuk bagian diskusi tim. |
| [url_panel_isu](url_panel_isu.md) | Panel Detail & Diskusi isu di dashboard; panelnya terbuka lewat `:target`. |

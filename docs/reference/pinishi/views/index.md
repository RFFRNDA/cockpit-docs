# pinishi.views

View halaman dashboard, issue tracker, MoM, diskusi proyek, endpoint API, dan CRUD berbasis kelas untuk aplikasi Pinishi.

## Definition

- **Type:** Module
- **Module:** Pinishi
- **Namespace:** `pinishi.views`

## Classes

| Class | Description |
| :--- | :--- |
| [AuthorOrModerator](classes/AuthorOrModerator/index.md) | A comment's author edits and deletes it; so does whoever may delete on this tab. |
| [BodCommentDeleteView](classes/BodCommentDeleteView/index.md) | Hapus komentar, pulang ke project tempat komentarnya tampil. |
| [BodCommentUpdateView](classes/BodCommentUpdateView/index.md) | View berbasis kelas untuk mengubah `BodComment` dengan pembatasan akses `AuthorOrModerator`. |
| [BodRequestCreateView](classes/BodRequestCreateView/index.md) | View berbasis kelas untuk membuat permintaan BoD baru (`BodRequest`). |
| [BodRequestDeleteView](classes/BodRequestDeleteView/index.md) | View berbasis kelas untuk menghapus `BodRequest` dan kembali ke tab approvals proyek terkait. |
| [BodRequestUpdateView](classes/BodRequestUpdateView/index.md) | View berbasis kelas untuk memperbarui data `BodRequest`. |
| [FormIsuTersempit](classes/FormIsuTersempit/index.md) | Menyiapkan form isu dari layar tempat tombolnya ditekan. |
| [MilestoneCashInView](classes/MilestoneCashInView/index.md) | Cash-in plan and actual of one milestone; the first save creates its row. |
| [MilestoneProcessCreateView](classes/MilestoneProcessCreateView/index.md) | View berbasis kelas untuk menambahkan langkah `MilestoneProcess` baru pada suatu milestone. |
| [MilestoneProcessDeleteView](classes/MilestoneProcessDeleteView/index.md) | View berbasis kelas untuk menghapus satu langkah `MilestoneProcess`. |
| [MilestoneProcessUpdateView](classes/MilestoneProcessUpdateView/index.md) | View berbasis kelas untuk mengubah langkah `MilestoneProcess`. |
| [MilestoneProcessViewMixin](classes/MilestoneProcessViewMixin/index.md) | A process reaches its project through its milestone, and lands back with that milestone open. |
| [ObstacleCommentDeleteView](classes/ObstacleCommentDeleteView/index.md) | View berbasis kelas untuk menghapus `ObstacleComment` dengan pembatasan akses `AuthorOrModerator`. |
| [ObstacleCommentUpdateView](classes/ObstacleCommentUpdateView/index.md) | View berbasis kelas untuk mengubah `ObstacleComment` dengan pembatasan akses `AuthorOrModerator`. |
| [ObstacleCreateView](classes/ObstacleCreateView/index.md) | View berbasis kelas untuk mencatat kendala (`Obstacle`) baru dengan opsi proyek, batch, dan tahap yang dipersempit. |
| [ObstacleDeleteView](classes/ObstacleDeleteView/index.md) | View berbasis kelas untuk menghapus data `Obstacle`. |
| [ObstacleUpdateView](classes/ObstacleUpdateView/index.md) | View berbasis kelas untuk mengubah data `Obstacle`. |
| [PaymentInstallmentCreateView](classes/PaymentInstallmentCreateView/index.md) | View berbasis kelas untuk mencatat cicilan pembayaran baru (`PaymentInstallment`) pada suatu `PaymentTerm`. |
| [PaymentInstallmentDeleteView](classes/PaymentInstallmentDeleteView/index.md) | View berbasis kelas untuk menghapus baris `PaymentInstallment`. |
| [PaymentInstallmentUpdateView](classes/PaymentInstallmentUpdateView/index.md) | View berbasis kelas untuk mengubah data `PaymentInstallment`. |
| [PaymentInstallmentViewMixin](classes/PaymentInstallmentViewMixin/index.md) | Mixin dasar untuk form tambah dan ubah `PaymentInstallment` beserta script input nominal. |
| [PaymentTermCreateView](classes/PaymentTermCreateView/index.md) | View berbasis kelas untuk menambahkan instrumen pembayaran (`PaymentTerm`) ke suatu `PurchasingActivity`. |
| [PaymentTermDeleteView](classes/PaymentTermDeleteView/index.md) | View berbasis kelas untuk menghapus `PaymentTerm`. |
| [PaymentTermUpdateView](classes/PaymentTermUpdateView/index.md) | View berbasis kelas untuk mengubah data `PaymentTerm`. |
| [ProjectCreateView](classes/ProjectCreateView/index.md) | View berbasis kelas untuk membuat data `Project` baru di Pinishi. |
| [ProjectDeleteView](classes/ProjectDeleteView/index.md) | View berbasis kelas untuk menghapus `Project` dengan perlindungan relasi terproteksi (`RefuseProtectedDeleteMixin`). |
| [ProjectUpdateView](classes/ProjectUpdateView/index.md) | View berbasis kelas untuk mengubah data `Project` di Pinishi. |
| [PulangKeProjectIni](classes/PulangKeProjectIni/index.md) | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| [PulangKeProjectTerkait](classes/PulangKeProjectTerkait/index.md) | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| [PurchasingActivityCommentDeleteView](classes/PurchasingActivityCommentDeleteView/index.md) | View berbasis kelas untuk menghapus `PurchasingActivityComment` dengan pembatasan akses `AuthorOrModerator`. |
| [PurchasingActivityCommentUpdateView](classes/PurchasingActivityCommentUpdateView/index.md) | View berbasis kelas untuk mengubah `PurchasingActivityComment` dengan pembatasan akses `AuthorOrModerator`. |
| [PurchasingActivityCreateView](classes/PurchasingActivityCreateView/index.md) | View berbasis kelas untuk membuat langkah aktivitas pengadaan (`PurchasingActivity`) baru. |
| [PurchasingActivityDeleteView](classes/PurchasingActivityDeleteView/index.md) | View berbasis kelas untuk menghapus data `PurchasingActivity`. |
| [PurchasingActivityUpdateView](classes/PurchasingActivityUpdateView/index.md) | View berbasis kelas untuk mengubah data `PurchasingActivity`. |
| [PurchasingPlanCreateView](classes/PurchasingPlanCreateView/index.md) | View berbasis kelas untuk menambahkan batch rencana pengadaan material (`PurchasingPlan`) baru. |
| [PurchasingPlanDeleteView](classes/PurchasingPlanDeleteView/index.md) | View berbasis kelas untuk menghapus batch rencana pengadaan (`PurchasingPlan`). |
| [PurchasingPlanUpdateView](classes/PurchasingPlanUpdateView/index.md) | View berbasis kelas untuk mengubah data batch `PurchasingPlan`. |
| [ShipmentCreateView](classes/ShipmentCreateView/index.md) | View berbasis kelas untuk menambahkan pengiriman baru (`Shipment`) pada suatu batch material. |
| [ShipmentDeleteView](classes/ShipmentDeleteView/index.md) | View berbasis kelas untuk menghapus data pengiriman (`Shipment`). |
| [ShipmentUpdateView](classes/ShipmentUpdateView/index.md) | View berbasis kelas untuk mengubah data pengiriman (`Shipment`). |
| [TaskRegisterCreateView](classes/TaskRegisterCreateView/index.md) | View berbasis kelas untuk menambahkan baris pekerjaan atau milestone (`TaskRegister`) baru. |
| [TaskRegisterDeleteView](classes/TaskRegisterDeleteView/index.md) | View berbasis kelas untuk menghapus baris `TaskRegister`. |
| [TaskRegisterUpdateView](classes/TaskRegisterUpdateView/index.md) | View berbasis kelas untuk mengubah baris `TaskRegister`. |

## Functions

| Function | Description |
| :--- | :--- |
| [add_comment](functions/add_comment.md) | A BoD comment on a BoD request; one on an issue has its own route, so each answers to its tab's scope. |
| [add_material_document](functions/add_material_document.md) | Unggah dokumen ke satu batch material, dari drawer di tab Materials. |
| [add_obstacle_bod_comment](functions/add_obstacle_bod_comment.md) | A BoD comment on an issue: the BoD channel of its thread, shown on the issue tracker. |
| [add_obstacle_comment](functions/add_obstacle_comment.md) | View POST untuk menambahkan komentar tim (`Channel.TEAM`) pada sebuah `Obstacle` lalu kembali ke drawer isu. |
| [add_obstacle_document](functions/add_obstacle_document.md) | Upload a document to one issue, from the issue's drawer in the Issues tab. |
| [add_project_discussion_message](functions/add_project_discussion_message.md) | View POST untuk mengirim pesan baru ke kartu Diskusi proyek dan mengembalikan respons melalui `discussion_done`. |
| [add_purchasing_activity_comment](functions/add_purchasing_activity_comment.md) | View POST untuk menyimpan komentar baru pada sebuah `PurchasingActivity` lalu mengarahkan kembali ke tab Materials. |
| [agent_source](functions/agent_source.md) | Tautan sumber di kartu laporan agent: tab, halaman, dan baris yang tepat. |
| [ai_analysis_api](functions/ai_analysis_api.md) | API endpoint to run AI analysis for a specific project. |
| [change_log_all_projects](functions/change_log_all_projects.md) | View halaman riwayat perubahan lintas seluruh proyek yang menolak akses dengan `PermissionDenied` bila pengguna tidak berizin. |
| [dashboard](functions/dashboard.md) | View utama dashboard proyek Pinishi yang mengarahkan ke proyek pertama jika `project_id` kosong serta menyiapkan tab, filter, paginasi, jadwal, material, kendala, BoD, dokumen, S-curve, dan analisis AI. |
| [delete_document](functions/delete_document.md) | View POST untuk menghapus `RelatedDocument` pada halaman MoM dan menampilkan pesan konfirmasi. |
| [delete_material_document](functions/delete_material_document.md) | Hapus dokumen material. Sengaja POST-only, dikonfirmasi lewat `cspConfirm`. |
| [delete_mom_api](functions/delete_mom_api.md) | Endpoint API POST untuk menghapus data `MoM` berdasarkan `mom_id` dan mengembalikan respons JSON. |
| [delete_obstacle_document](functions/delete_obstacle_document.md) | View POST untuk menghapus `ObstacleDocument` dan mengarahkan kembali ke tab Documents atau drawer isu asal. |
| [delete_project_discussion_message](functions/delete_project_discussion_message.md) | View POST untuk menghapus pesan diskusi milik pengguna sendiri lalu mengembalikan respons `discussion_done`. |
| [discussion_context](functions/discussion_context.md) | Potongan terbaru kartu Diskusi berikut jumlah pesan yang tidak ikut. |
| [discussion_done](functions/discussion_done.md) | Jawaban sesudah pesan disimpan. |
| [discussion_etag](functions/discussion_etag.md) | Fungsi penghasil nilai ETag untuk endpoint log diskusi berdasarkan versi template, tanggal lokal, ID pengguna, jumlah pesan, ID terakhir, dan waktu sunting terbaru. |
| [issue_tracker](functions/issue_tracker.md) | View pelacak isu Pinishi yang menampilkan daftar aktif dan terselesaikan dari `Obstacle` dan `BodRequest` beserta pencarian, filter, dan paginasi. |
| [manual](functions/manual.md) | The module manual, with the late and urgency rules in the words the dashboard uses. |
| [milestone_item_add](functions/milestone_item_add.md) | View POST untuk menambahkan `MilestoneProcessItem` (`DETAIL` atau `APPROVAL`) pada suatu `MilestoneProcess` dan memperbarui tab Milestones. |
| [milestone_item_delete](functions/milestone_item_delete.md) | View POST untuk menghapus satu `MilestoneProcessItem` dan memperbarui tampilan tab Milestones. |
| [milestone_item_update](functions/milestone_item_update.md) | Rename or tick one item. The whole item form is posted each time, so `done` is its current state. |
| [milestone_process_status](functions/milestone_process_status.md) | View POST untuk memperbarui `status` sebuah `MilestoneProcess` dan merender ulang respons tab Milestones. |
| [mom_detail_api](functions/mom_detail_api.md) | Endpoint API GET yang mengembalikan detail lengkap `MoM` beserta daftar `MoMAgenda` dalam format JSON. |
| [nama_pengguna_aktif](functions/nama_pengguna_aktif.md) | Username untuk pemilih sebutan di kotak komentar. |
| [origin_page](functions/origin_page.md) | Halaman asal pengguna kalau ia halaman pinishi milik `project_id`, selain itu None. |
| [own_discussion_message](functions/own_discussion_message.md) | Pesan milik pengguna yang login; milik orang lain dijawab 404. |
| [project_discussion](functions/project_discussion.md) | Isi log kartu Diskusi, dibaca ulang skrip kartunya tiap beberapa detik. |
| [project_mom](functions/project_mom.md) | View halaman MoM proyek yang menampilkan, mencari, menyaring format dokumen, serta menangani unggah `RelatedDocument` baru. |
| [resolve_bod_request](functions/resolve_bod_request.md) | View POST untuk menandai sebuah `BodRequest` sebagai selesai (`is_resolved=True`) lalu kembali ke halaman asal atau tab approvals. |
| [resolve_obstacle](functions/resolve_obstacle.md) | View POST untuk menandai sebuah `Obstacle` sebagai selesai (`is_resolved=True`) lalu kembali ke halaman asal atau tab issues. |
| [save_mom_api](functions/save_mom_api.md) | Endpoint API POST untuk membuat atau memperbarui `MoM` beserta seluruh butir `MoMAgenda` terkait dalam format JSON. |
| [sees_all_projects_history](functions/sees_all_projects_history.md) | Memeriksa apakah pengguna terautentikasi memiliki izin melihat riwayat perubahan seluruh proyek (`rbac.HISTORY`). |
| [task_no_check](functions/task_no_check.md) | Cek apakah nomor task sudah dipakai pada project tujuan. |
| [update_project_discussion_message](functions/update_project_discussion_message.md) | View POST untuk memperbarui teks pesan diskusi milik pengguna sendiri, mencatat `edited_at`, dan mengembalikan status `discussion_done`. |
| [urgent_chunk](functions/urgent_chunk.md) | One slice of the Overview's urgent-material list, plus where the next one starts. |
| [urgent_materials_chunk](functions/urgent_materials_chunk.md) | Next items for the urgent-material list's infinite scroll on the Overview. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DISCUSSION_LIMIT](attributes/DISCUSSION_LIMIT.md) | Batas maksimum jumlah pesan diskusi terbaru (50) yang dimuat pada kartu Diskusi di tab Overview. |
| [logger](attributes/logger.md) | Instance logger modul Python untuk mencatat log kesalahan pada `pinishi.views`. |
| [ORIGIN_PAGES](attributes/ORIGIN_PAGES.md) | Himpunan beku nama rute halaman pinishi milik satu proyek yang sah dijadikan tujuan kembali (`origin_page`). |
| [URGENT_CHUNK_SIZE](attributes/URGENT_CHUNK_SIZE.md) | Jumlah item per potongan (10) untuk daftar material mendesak pada tab Overview. |

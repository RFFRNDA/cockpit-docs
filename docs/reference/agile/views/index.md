# agile.views

View modul Agile untuk daftar project, story, sprint, epic, task, bug, papan Kanban sprint, Gantt chart, ekspor Excel, dan notifikasi.

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.views`

## Classes

| Class | Description |
| :--- | :--- |
| [BaseAgileCreateView](classes/BaseAgileCreateView/index.md) | Kelas dasar CreateView generik modul Agile yang menampilkan form pembuatan model dan mengirim notifikasi assignee baru. |
| [BaseAgileDeleteView](classes/BaseAgileDeleteView/index.md) | Kelas dasar DeleteView generik modul Agile untuk konfirmasi dan penghapusan instance model. |
| [BaseAgileUpdateView](classes/BaseAgileUpdateView/index.md) | Kelas dasar UpdateView generik modul Agile yang menampilkan form pembaruan model dan mengirim notifikasi assignee baru. |
| [BugCreateView](classes/BugCreateView/index.md) | CreateView untuk menambahkan Bug baru menggunakan BugCreateForm. |
| [BugDeleteView](classes/BugDeleteView/index.md) | DeleteView untuk menghapus satu instance Bug. |
| [BugUpdateView](classes/BugUpdateView/index.md) | UpdateView untuk memperbarui data satu Bug menggunakan BugForm. |
| [EpicCreateView](classes/EpicCreateView/index.md) | CreateView untuk menambahkan Epic baru menggunakan EpicForm. |
| [EpicDeleteView](classes/EpicDeleteView/index.md) | DeleteView untuk menghapus satu instance Epic. |
| [EpicUpdateView](classes/EpicUpdateView/index.md) | UpdateView untuk memperbarui data satu Epic menggunakan EpicForm. |
| [GenericList](classes/GenericList/index.md) | Deklarasi satu daftar generik modul agile. |
| [ProjectCreateView](classes/ProjectCreateView/index.md) | CreateView untuk menambahkan Project Scrum baru menggunakan ProjectForm. |
| [ProjectDeleteView](classes/ProjectDeleteView/index.md) | DeleteView untuk menghapus satu instance Project. |
| [ProjectUpdateView](classes/ProjectUpdateView/index.md) | UpdateView untuk memperbarui data satu Project menggunakan ProjectForm. |
| [SprintCreateView](classes/SprintCreateView/index.md) | CreateView untuk menambahkan Sprint baru menggunakan SprintCreateForm. |
| [SprintDeleteView](classes/SprintDeleteView/index.md) | DeleteView untuk menghapus satu instance Sprint. |
| [SprintUpdateView](classes/SprintUpdateView/index.md) | UpdateView untuk memperbarui data satu Sprint menggunakan SprintForm. |
| [TaskCreateView](classes/TaskCreateView/index.md) | CreateView dengan TaskEvidenceMixin untuk menambahkan Task baru beserta berkas bukti. |
| [TaskDeleteView](classes/TaskDeleteView/index.md) | DeleteView untuk menghapus satu instance Task. |
| [TaskEvidenceMixin](classes/TaskEvidenceMixin/index.md) | Simpan berkas bukti dari field `evidence` form Task, dan tampilkan yang sudah ada. |
| [TaskUpdateView](classes/TaskUpdateView/index.md) | UpdateView dengan TaskEvidenceMixin untuk memperbarui Task dan menambahkan berkas bukti. |
| [UserStoryDeleteView](classes/UserStoryDeleteView/index.md) | DeleteView untuk menghapus satu instance UserStory dan kembali ke daftar story. |
| [UserStoryUpdateView](classes/UserStoryUpdateView/index.md) | UpdateView untuk memperbarui satu UserStory menggunakan UserStoryForm dan kembali ke daftar story. |

## Functions

| Function | Description |
| :--- | :--- |
| [agile_dashboard](functions/agile_dashboard.md) | Papan kanban sprint yang sedang berjalan, atau sprint terakhir. |
| [agile_gantt_chart](functions/agile_gantt_chart.md) | Jadwal sprint modul agile, plus story yang belum dijadwalkan. |
| [notification_open](functions/notification_open.md) | Tandai satu kabar sudah dibaca, lalu buka halaman yang dituju. |
| [notification_read_all](functions/notification_read_all.md) | Tandai semua kabar user ini sudah dibaca, lalu kembali ke halaman asalnya. |
| [project_excel](functions/project_excel.md) | Berkas papan SDLC berisi project yang sedang tersaring di layar. |
| [project_list](functions/project_list.md) | Daftar project, sekaligus pintu masuk modul agile, dengan infografisnya. |
| [project_rows](functions/project_rows.md) | Tabel daftar project saja, diambil halamannya lewat htmx. |
| [project_table_spec](functions/project_table_spec.md) | Deklarasi tabel daftar project. |
| [sprint_kanban_board](functions/sprint_kanban_board.md) | Papan kanban satu sprint yang disebut alamatnya. |
| [story_create](functions/story_create.md) | Creates a new User Story via HTMX/Alpine modal. |
| [story_list](functions/story_list.md) | Daftar story, dengan modal pembuatan story. |
| [story_rows](functions/story_rows.md) | Tabel daftar story saja, diambil halamannya lewat htmx. |
| [story_table_spec](functions/story_table_spec.md) | Deklarasi tabel daftar story, dengan bentuk yang sama seperti daftar lain. |
| [task_attachment_delete](functions/task_attachment_delete.md) | Buang satu berkas bukti dari sebuah Task, lalu kembali ke form Task-nya. |
| [update_story_status](functions/update_story_status.md) | HTMX Endpoint: Triggered when a card is dropped in a new column. Updates the story's status and returns an updated card fragment. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BUG_LIST](attributes/BUG_LIST.md) | Konfigurasi GenericList untuk halaman daftar Bug beserta kolom proyek, story, keparahan, status, pelapor, dan assignee. |
| [EPIC_LIST](attributes/EPIC_LIST.md) | Konfigurasi GenericList untuk halaman daftar Epic beserta kolom proyek dan pencarian judul atau ringkasan. |
| [GENERIC_LISTS](attributes/GENERIC_LISTS.md) | Tuple berisi keempat konfigurasi GenericList yaitu SPRINT_LIST, EPIC_LIST, TASK_LIST, dan BUG_LIST. |
| [LATEST_TASKS](attributes/LATEST_TASKS.md) | Jumlah maksimal task terbaru (8) yang ditampilkan pada halaman daftar proyek sebagai jejak aktivitas. |
| [PROJECT_PAGE_SIZE](attributes/PROJECT_PAGE_SIZE.md) | Jumlah baris per halaman (10) pada tabel daftar proyek Agile. |
| [SLUG](attributes/SLUG.md) | Slug izin modul 'agile' yang dipakai untuk memeriksa hak akses tulis. |
| [SPRINT_LIST](attributes/SPRINT_LIST.md) | Konfigurasi GenericList untuk halaman daftar Sprint beserta kolom proyek, status, tanggal mulai, tanggal selesai, dan kapasitas. |
| [TASK_LIST](attributes/TASK_LIST.md) | Konfigurasi GenericList untuk halaman daftar Task beserta kolom story, jenis, status, assignee, estimasi jam, dan bukti. |

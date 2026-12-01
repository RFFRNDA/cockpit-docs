# agile.views

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.views`

## Classes

| Class | Description |
| :--- | :--- |
| [BaseAgileCreateView](classes/BaseAgileCreateView/index.md) | - |
| [BaseAgileDeleteView](classes/BaseAgileDeleteView/index.md) | - |
| [BaseAgileUpdateView](classes/BaseAgileUpdateView/index.md) | - |
| [BugCreateView](classes/BugCreateView/index.md) | - |
| [BugDeleteView](classes/BugDeleteView/index.md) | - |
| [BugUpdateView](classes/BugUpdateView/index.md) | - |
| [EpicCreateView](classes/EpicCreateView/index.md) | - |
| [EpicDeleteView](classes/EpicDeleteView/index.md) | - |
| [EpicUpdateView](classes/EpicUpdateView/index.md) | - |
| [GenericList](classes/GenericList/index.md) | Deklarasi satu daftar generik modul agile. |
| [ProjectCreateView](classes/ProjectCreateView/index.md) | - |
| [ProjectDeleteView](classes/ProjectDeleteView/index.md) | - |
| [ProjectUpdateView](classes/ProjectUpdateView/index.md) | - |
| [SprintCreateView](classes/SprintCreateView/index.md) | - |
| [SprintDeleteView](classes/SprintDeleteView/index.md) | - |
| [SprintUpdateView](classes/SprintUpdateView/index.md) | - |
| [TaskCreateView](classes/TaskCreateView/index.md) | - |
| [TaskDeleteView](classes/TaskDeleteView/index.md) | - |
| [TaskEvidenceMixin](classes/TaskEvidenceMixin/index.md) | Simpan berkas bukti dari field `evidence` form Task, dan tampilkan yang sudah ada. |
| [TaskUpdateView](classes/TaskUpdateView/index.md) | - |
| [UserStoryDeleteView](classes/UserStoryDeleteView/index.md) | - |
| [UserStoryUpdateView](classes/UserStoryUpdateView/index.md) | - |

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
| [BUG_LIST](attributes/BUG_LIST.md) | - |
| [EPIC_LIST](attributes/EPIC_LIST.md) | - |
| [GENERIC_LISTS](attributes/GENERIC_LISTS.md) | - |
| [LATEST_TASKS](attributes/LATEST_TASKS.md) | - |
| [PROJECT_PAGE_SIZE](attributes/PROJECT_PAGE_SIZE.md) | - |
| [SLUG](attributes/SLUG.md) | - |
| [SPRINT_LIST](attributes/SPRINT_LIST.md) | - |
| [TASK_LIST](attributes/TASK_LIST.md) | - |

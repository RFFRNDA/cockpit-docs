# agile.models

Model papan Scrum (Project, Sprint, Epic, UserStory, Task, Bug), lampiran task, notifikasi Agile, serta ekspor ulang model Kanban dan taskreport.

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.models`

## Classes

| Class | Description |
| :--- | :--- |
| [Board](classes/Board/index.md) | Model papan proyek Kanban yang menyimpan kunci awalan nomor card dan penghitung nomor urut. |
| [BoardMember](classes/BoardMember/index.md) | A person a board offers when a card is given a reporter or an assignee. |
| [Bug](classes/Bug/index.md) | Defects linked to Stories or discovered during testing. |
| [CardAttachment](classes/CardAttachment/index.md) | A file on a card: a screenshot, a document, a log. |
| [CardEvent](classes/CardEvent/index.md) | One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of them filters on `kind=MOVED`. |
| [CardEvidence](classes/CardEvidence/index.md) | A post of proof of work on a card, with the files it carries; a reply points at the post it answers. |
| [Column](classes/Column/index.md) | Model kolom pada papan Kanban yang mengelompokkan card menurut posisi dan kategori status. |
| [Epic](classes/Epic/index.md) | Model pengelompokan tema kerja besar dalam satu Project Scrum yang menaungi beberapa UserStory. |
| [ExternalRef](classes/ExternalRef/index.md) | One GitLab issue or merge request tied to a card. |
| [Issue](classes/Issue/index.md) | Model card pada papan Kanban yang menyimpan nomor urut per papan, kolom, prioritas, penugasan, tenggat, dan riwayat perpindahan. |
| [Label](classes/Label/index.md) | Model label bersama lintas papan Kanban untuk menandai card dengan nama unik tanpa membedakan huruf besar-kecil dan kode warna. |
| [Notification](classes/Notification/index.md) | Satu kabar Agile untuk satu user, dibaca lewat lonceng di kepala halaman. |
| [Project](classes/Project/index.md) | Model proyek Scrum yang menyimpan kode unik, deskripsi, Product Owner, Scrum Master, dan daftar anggota tim. |
| [ReportSummary](classes/ReportSummary/index.md) | The AI summary of one person's work over a period. |
| [RepositoryLink](classes/RepositoryLink/index.md) | A code repository whose issues and merge requests feed one board. |
| [Sprint](classes/Sprint/index.md) | Model iterasi waktu (sprint) dalam satu Project Scrum lengkap dengan tujuan, rentang tanggal, status, dan kapasitas story points. |
| [Task](classes/Task/index.md) | Sub-tasks assigned to developers within a User Story. |
| [TaskAttachment](classes/TaskAttachment/index.md) | Bukti pengerjaan sebuah Task: dokumen, gambar, slide, atau halaman HTML. |
| [TimeStampedModel](classes/TimeStampedModel/index.md) | Abstract base model for tracking creation and modification dates. |
| [UserStory](classes/UserStory/index.md) | Model User Story dalam satu Project Scrum yang dapat dikaitkan ke Epic, Sprint, prioritas, status alur kerja, story points, dan assignee. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [User](attributes/User.md) | Model user aktif Django yang diperoleh melalui get_user_model(). |

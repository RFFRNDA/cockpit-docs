# Classes (agile.models)

| Class | Description |
| :--- | :--- |
| [Board](Board/index.md) | Model papan proyek Kanban yang menyimpan kunci awalan nomor card dan penghitung nomor urut. |
| [BoardMember](BoardMember/index.md) | A person a board offers when a card is given a reporter or an assignee. |
| [Bug](Bug/index.md) | Defects linked to Stories or discovered during testing. |
| [CardAttachment](CardAttachment/index.md) | A file on a card: a screenshot, a document, a log. |
| [CardEvent](CardEvent/index.md) | One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of them filters on `kind=MOVED`. |
| [CardEvidence](CardEvidence/index.md) | A post of proof of work on a card, with the files it carries; a reply points at the post it answers. |
| [Column](Column/index.md) | Model kolom pada papan Kanban yang mengelompokkan card menurut posisi dan kategori status. |
| [Epic](Epic/index.md) | Model pengelompokan tema kerja besar dalam satu Project Scrum yang menaungi beberapa UserStory. |
| [ExternalRef](ExternalRef/index.md) | One GitLab issue or merge request tied to a card. |
| [Issue](Issue/index.md) | Model card pada papan Kanban yang menyimpan nomor urut per papan, kolom, prioritas, penugasan, tenggat, dan riwayat perpindahan. |
| [Label](Label/index.md) | Model label bersama lintas papan Kanban untuk menandai card dengan nama unik tanpa membedakan huruf besar-kecil dan kode warna. |
| [Notification](Notification/index.md) | Satu kabar Agile untuk satu user, dibaca lewat lonceng di kepala halaman. |
| [Project](Project/index.md) | Model proyek Scrum yang menyimpan kode unik, deskripsi, Product Owner, Scrum Master, dan daftar anggota tim. |
| [ReportSummary](ReportSummary/index.md) | The AI summary of one person's work over a period. |
| [RepositoryLink](RepositoryLink/index.md) | A code repository whose issues and merge requests feed one board. |
| [Sprint](Sprint/index.md) | Model iterasi waktu (sprint) dalam satu Project Scrum lengkap dengan tujuan, rentang tanggal, status, dan kapasitas story points. |
| [Task](Task/index.md) | Sub-tasks assigned to developers within a User Story. |
| [TaskAttachment](TaskAttachment/index.md) | Bukti pengerjaan sebuah Task: dokumen, gambar, slide, atau halaman HTML. |
| [TimeStampedModel](TimeStampedModel/index.md) | Abstract base model for tracking creation and modification dates. |
| [UserStory](UserStory/index.md) | Model User Story dalam satu Project Scrum yang dapat dikaitkan ke Epic, Sprint, prioritas, status alur kerja, story points, dan assignee. |

# agile.kanban.models

The Kanban sub of the agile module: boards, columns and cards, with no link to the Scrum tables.

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.kanban.models`

## Classes

| Class | Description |
| :--- | :--- |
| [Board](classes/Board/index.md) | Model papan proyek Kanban yang menyimpan kunci awalan nomor card dan penghitung nomor urut. |
| [BoardMember](classes/BoardMember/index.md) | A person a board offers when a card is given a reporter or an assignee. |
| [CardAttachment](classes/CardAttachment/index.md) | A file on a card: a screenshot, a document, a log. |
| [CardEvent](classes/CardEvent/index.md) | One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of them filters on `kind=MOVED`. |
| [CardEvidence](classes/CardEvidence/index.md) | A post of proof of work on a card, with the files it carries; a reply points at the post it answers. |
| [Column](classes/Column/index.md) | Model kolom pada papan Kanban yang mengelompokkan card menurut posisi dan kategori status. |
| [ExternalRef](classes/ExternalRef/index.md) | One GitLab issue or merge request tied to a card. |
| [Issue](classes/Issue/index.md) | Model card pada papan Kanban yang menyimpan nomor urut per papan, kolom, prioritas, penugasan, tenggat, dan riwayat perpindahan. |
| [Label](classes/Label/index.md) | Model label bersama lintas papan Kanban untuk menandai card dengan nama unik tanpa membedakan huruf besar-kecil dan kode warna. |
| [RepositoryLink](classes/RepositoryLink/index.md) | A code repository whose issues and merge requests feed one board. |

## Functions

| Function | Description |
| :--- | :--- |
| [move_cards_to_another_column](functions/move_cards_to_another_column.md) | A deleted column hands its cards to another column of their board; cards of a deleted board go with it. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DEFAULT_COLUMNS](attributes/DEFAULT_COLUMNS.md) | Tuple lima pasangan nama dan kategori kolom bawaan yang dibuat saat papan Kanban baru diinisialisasi. |
| [User](attributes/User.md) | Model user aktif Django yang diperoleh melalui get_user_model(). |

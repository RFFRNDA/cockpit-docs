# Classes (agile.models)

| Class | Description |
| :--- | :--- |
| [Board](Board/index.md) | - |
| [BoardMember](BoardMember/index.md) | A person a board offers when a card is given a reporter or an assignee. |
| [Bug](Bug/index.md) | Defects linked to Stories or discovered during testing. |
| [CardAttachment](CardAttachment/index.md) | A file on a card: a screenshot, a document, a log. |
| [CardEvent](CardEvent/index.md) | One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of them filters on `kind=MOVED`. |
| [CardEvidence](CardEvidence/index.md) | A post of proof of work on a card, with the files it carries; a reply points at the post it answers. |
| [Column](Column/index.md) | - |
| [Epic](Epic/index.md) | - |
| [ExternalRef](ExternalRef/index.md) | One GitLab issue or merge request tied to a card. |
| [Issue](Issue/index.md) | - |
| [Label](Label/index.md) | - |
| [Notification](Notification/index.md) | Satu kabar Agile untuk satu user, dibaca lewat lonceng di kepala halaman. |
| [Project](Project/index.md) | - |
| [ReportSummary](ReportSummary/index.md) | The AI summary of one person's work over a period. |
| [RepositoryLink](RepositoryLink/index.md) | A code repository whose issues and merge requests feed one board. |
| [Sprint](Sprint/index.md) | - |
| [Task](Task/index.md) | Sub-tasks assigned to developers within a User Story. |
| [TaskAttachment](TaskAttachment/index.md) | Bukti pengerjaan sebuah Task: dokumen, gambar, slide, atau halaman HTML. |
| [TimeStampedModel](TimeStampedModel/index.md) | Abstract base model for tracking creation and modification dates. |
| [UserStory](UserStory/index.md) | - |

# Classes (agile.kanban.models)

| Class | Description |
| :--- | :--- |
| [Board](Board/index.md) | - |
| [BoardMember](BoardMember/index.md) | A person a board offers when a card is given a reporter or an assignee. |
| [CardAttachment](CardAttachment/index.md) | A file on a card: a screenshot, a document, a log. |
| [CardEvent](CardEvent/index.md) | One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of them filters on `kind=MOVED`. |
| [CardEvidence](CardEvidence/index.md) | A post of proof of work on a card, with the files it carries; a reply points at the post it answers. |
| [Column](Column/index.md) | - |
| [ExternalRef](ExternalRef/index.md) | One GitLab issue or merge request tied to a card. |
| [Issue](Issue/index.md) | - |
| [Label](Label/index.md) | - |
| [RepositoryLink](RepositoryLink/index.md) | A code repository whose issues and merge requests feed one board. |

# agile.kanban.views

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.kanban.views`

## Functions

| Function | Description |
| :--- | :--- |
| [current_board](functions/current_board.md) | The board named by `?board=` or a posted `board`, else the last one picked, else the first; None without boards. |
| [kanban_attachment_delete](functions/kanban_attachment_delete.md) | - |
| [kanban_board](functions/kanban_board.md) | - |
| [kanban_board_create](functions/kanban_board_create.md) | - |
| [kanban_board_update](functions/kanban_board_update.md) | - |
| [kanban_column_create](functions/kanban_column_create.md) | - |
| [kanban_column_delete](functions/kanban_column_delete.md) | - |
| [kanban_column_list](functions/kanban_column_list.md) | - |
| [kanban_column_update](functions/kanban_column_update.md) | - |
| [kanban_issue_bulk_create](functions/kanban_issue_bulk_create.md) | - |
| [kanban_issue_create](functions/kanban_issue_create.md) | - |
| [kanban_issue_delete](functions/kanban_issue_delete.md) | - |
| [kanban_issue_detail](functions/kanban_issue_detail.md) | - |
| [kanban_issue_note_create](functions/kanban_issue_note_create.md) | A line in the history of the card, said by whoever writes to the board (the one who assigned the work). |
| [kanban_issue_update](functions/kanban_issue_update.md) | - |
| [may_act_on](functions/may_act_on.md) | Evidence goes on a card, and the card is moved, by the person it is assigned to or by anyone who may write to the board. |
| [may_work_on](functions/may_work_on.md) | What the page asks to draw a grip or a form: `may_act_on` and the scope. The POST routes get the scope from the middleware. |
| [remember_board](functions/remember_board.md) | - |
| [update_kanban_issue_column](functions/update_kanban_issue_column.md) | - |
| [with_board](functions/with_board.md) | Passes the current board as the first argument; with no board yet, sends the person to make one. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DONE_VISIBLE_DAYS](attributes/DONE_VISIBLE_DAYS.md) | - |
| [NOTE_MAX](attributes/NOTE_MAX.md) | - |
| [User](attributes/User.md) | - |

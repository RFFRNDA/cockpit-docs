# agile.kanban.views

View papan Kanban untuk pengelolaan board, kolom, card, catatan, lampiran, dan hak akses pengerjaan.

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.kanban.views`

## Functions

| Function | Description |
| :--- | :--- |
| [current_board](functions/current_board.md) | The board named by `?board=` or a posted `board`, else the last one picked, else the first; None without boards. |
| [kanban_attachment_delete](functions/kanban_attachment_delete.md) | Endpoint POST untuk menghapus satu CardAttachment lalu mengarahkan kembali ke halaman detail card. |
| [kanban_board](functions/kanban_board.md) | View GET untuk merender papan Kanban beserta kolom, status batas WIP, filter aktif, dan daftar card. |
| [kanban_board_create](functions/kanban_board_create.md) | View GET/POST untuk membuat papan Kanban baru baik melalui dialog modal maupun halaman form. |
| [kanban_board_update](functions/kanban_board_update.md) | View GET/POST untuk memperbarui pengaturan papan Kanban tertentu melalui dialog modal atau halaman form. |
| [kanban_column_create](functions/kanban_column_create.md) | View GET/POST untuk menambahkan kolom baru pada papan Kanban yang sedang aktif. |
| [kanban_column_delete](functions/kanban_column_delete.md) | View GET/POST untuk menghapus kolom papan Kanban sambil memindahkan card di dalamnya ke kolom target secara tercatat. |
| [kanban_column_list](functions/kanban_column_list.md) | View GET untuk menampilkan daftar kolom pada papan Kanban aktif beserta jumlah card di tiap kolom. |
| [kanban_column_update](functions/kanban_column_update.md) | View GET/POST untuk mengubah nama, posisi, kategori, atau batas WIP satu kolom Kanban. |
| [kanban_issue_bulk_create](functions/kanban_issue_bulk_create.md) | View GET/POST untuk membuat banyak card Kanban sekaligus pada papan aktif menggunakan BulkCardForm. |
| [kanban_issue_create](functions/kanban_issue_create.md) | View GET/POST untuk membuat satu card Kanban baru baik lewat modal, fetch AJAX, maupun halaman form biasa. |
| [kanban_issue_delete](functions/kanban_issue_delete.md) | Endpoint POST untuk menghapus satu card Kanban lalu mengarahkan kembali ke papan aktif. |
| [kanban_issue_detail](functions/kanban_issue_detail.md) | View GET untuk menampilkan halaman detail satu card Kanban beserta lampiran, utas bukti kerja, mentor, dan riwayat peristiwa. |
| [kanban_issue_note_create](functions/kanban_issue_note_create.md) | A line in the history of the card, said by whoever writes to the board (the one who assigned the work). |
| [kanban_issue_update](functions/kanban_issue_update.md) | View GET/POST untuk memperbarui data dan lampiran satu card Kanban menggunakan IssueForm. |
| [may_act_on](functions/may_act_on.md) | Evidence goes on a card, and the card is moved, by the person it is assigned to or by anyone who may write to the board. |
| [may_work_on](functions/may_work_on.md) | What the page asks to draw a grip or a form: `may_act_on` and the scope. The POST routes get the scope from the middleware. |
| [remember_board](functions/remember_board.md) | Menyimpan key papan Kanban yang sedang dipilih ke dalam sesi pengguna. |
| [update_kanban_issue_column](functions/update_kanban_issue_column.md) | Endpoint POST untuk memindahkan card ke kolom baru dan memperbarui urutan rank card yang diizinkan di kolom tujuan. |
| [with_board](functions/with_board.md) | Passes the current board as the first argument; with no board yet, sends the person to make one. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DONE_VISIBLE_DAYS](attributes/DONE_VISIBLE_DAYS.md) | Batas jumlah hari (14) card berstatus selesai tetap tampil di papan sebelum disembunyikan oleh filter bawaan. |
| [NOTE_MAX](attributes/NOTE_MAX.md) | Batas panjang maksimal (2000 karakter) untuk satu catatan riwayat card. |
| [User](attributes/User.md) | Model user aktif Django yang diperoleh melalui get_user_model(). |

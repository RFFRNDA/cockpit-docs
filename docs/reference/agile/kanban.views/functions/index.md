# Functions (agile.kanban.views)

| Function | Description |
| :--- | :--- |
| [current_board](current_board.md) | The board named by `?board=` or a posted `board`, else the last one picked, else the first; None without boards. |
| [kanban_attachment_delete](kanban_attachment_delete.md) | Endpoint POST untuk menghapus satu CardAttachment lalu mengarahkan kembali ke halaman detail card. |
| [kanban_board](kanban_board.md) | View GET untuk merender papan Kanban beserta kolom, status batas WIP, filter aktif, dan daftar card. |
| [kanban_board_create](kanban_board_create.md) | View GET/POST untuk membuat papan Kanban baru baik melalui dialog modal maupun halaman form. |
| [kanban_board_update](kanban_board_update.md) | View GET/POST untuk memperbarui pengaturan papan Kanban tertentu melalui dialog modal atau halaman form. |
| [kanban_column_create](kanban_column_create.md) | View GET/POST untuk menambahkan kolom baru pada papan Kanban yang sedang aktif. |
| [kanban_column_delete](kanban_column_delete.md) | View GET/POST untuk menghapus kolom papan Kanban sambil memindahkan card di dalamnya ke kolom target secara tercatat. |
| [kanban_column_list](kanban_column_list.md) | View GET untuk menampilkan daftar kolom pada papan Kanban aktif beserta jumlah card di tiap kolom. |
| [kanban_column_update](kanban_column_update.md) | View GET/POST untuk mengubah nama, posisi, kategori, atau batas WIP satu kolom Kanban. |
| [kanban_issue_bulk_create](kanban_issue_bulk_create.md) | View GET/POST untuk membuat banyak card Kanban sekaligus pada papan aktif menggunakan BulkCardForm. |
| [kanban_issue_create](kanban_issue_create.md) | View GET/POST untuk membuat satu card Kanban baru baik lewat modal, fetch AJAX, maupun halaman form biasa. |
| [kanban_issue_delete](kanban_issue_delete.md) | Endpoint POST untuk menghapus satu card Kanban lalu mengarahkan kembali ke papan aktif. |
| [kanban_issue_detail](kanban_issue_detail.md) | View GET untuk menampilkan halaman detail satu card Kanban beserta lampiran, utas bukti kerja, mentor, dan riwayat peristiwa. |
| [kanban_issue_note_create](kanban_issue_note_create.md) | A line in the history of the card, said by whoever writes to the board (the one who assigned the work). |
| [kanban_issue_update](kanban_issue_update.md) | View GET/POST untuk memperbarui data dan lampiran satu card Kanban menggunakan IssueForm. |
| [may_act_on](may_act_on.md) | Evidence goes on a card, and the card is moved, by the person it is assigned to or by anyone who may write to the board. |
| [may_work_on](may_work_on.md) | What the page asks to draw a grip or a form: `may_act_on` and the scope. The POST routes get the scope from the middleware. |
| [remember_board](remember_board.md) | Menyimpan key papan Kanban yang sedang dipilih ke dalam sesi pengguna. |
| [update_kanban_issue_column](update_kanban_issue_column.md) | Endpoint POST untuk memindahkan card ke kolom baru dan memperbarui urutan rank card yang diizinkan di kolom tujuan. |
| [with_board](with_board.md) | Passes the current board as the first argument; with no board yet, sends the person to make one. |

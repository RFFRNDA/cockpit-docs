# ship_monitor.views

View halaman depan, login/logout, endpoint navigasi landing (mindmap dan intent bar), penghapusan jejak kunjungan Quick Access, serta handler halaman error 500.

## Definition

- **Type:** Module
- **Module:** Ship Monitor
- **Namespace:** `ship_monitor.views`

## Classes

| Class | Description |
| :--- | :--- |
| [LandingView](classes/LandingView/index.md) | Halaman depan, yang untuk pengunjung tanpa sesi adalah halaman login. |

## Functions

| Function | Description |
| :--- | :--- |
| [forget_visit](functions/forget_visit.md) | Remove one page from the person's own "Quick Access" band, as a browser's most-visited tile is removed. |
| [nav_answer](functions/nav_answer.md) | The answer card for `q` (`ship_monitor/intent.py` `answer_card`), as HTML to put under the intent bar. |
| [nav_branch](functions/nav_branch.md) | Sepotong isi satu cabang mindmap, sebagai <li> yang siap ditempelkan. |
| [nav_intent](functions/nav_intent.md) | What the landing's intent bar shows for `q`: pages, projects, and visited pages, as JSON. |
| [nav_remark](functions/nav_remark.md) | The module Secretary's reading of the answer card's rows, as JSON `{name, paragraphs}`. |
| [server_error](functions/server_error.md) | The 500 page, carrying the request id and nothing else about the fault. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [logger](attributes/logger.md) | Instance logger modul ship_monitor.views yang digunakan untuk mencatat error seperti kegagalan pada nav_remark. |

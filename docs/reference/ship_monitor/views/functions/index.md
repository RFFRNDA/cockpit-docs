# Functions (ship_monitor.views)

| Function | Description |
| :--- | :--- |
| [forget_visit](forget_visit.md) | Remove one page from the person's own "Quick Access" band, as a browser's most-visited tile is removed. |
| [nav_answer](nav_answer.md) | The answer card for `q` (`ship_monitor/intent.py` `answer_card`), as HTML to put under the intent bar. |
| [nav_branch](nav_branch.md) | Sepotong isi satu cabang mindmap, sebagai <li> yang siap ditempelkan. |
| [nav_intent](nav_intent.md) | What the landing's intent bar shows for `q`: pages, projects, and visited pages, as JSON. |
| [nav_remark](nav_remark.md) | The module Secretary's reading of the answer card's rows, as JSON `{name, paragraphs}`. |
| [server_error](server_error.md) | The 500 page, carrying the request id and nothing else about the fault. |

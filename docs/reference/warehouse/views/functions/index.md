# Functions (warehouse.views)

| Function | Description |
| :--- | :--- |
| [check](check.md) | The materials a project needs, and where each can come from before a PR goes out. |
| [classes](classes.md) | Every work group name's lead-time class and component type; a holder of `rbac.CLASSES` confirms them here. |
| [classes_confirm](classes_confirm.md) | Confirm one name's class and component as given; the page it came from opens again, filters kept. |
| [insight](insight.md) | The Warehouse Agent's block: its report over the three tabs, its Supervisor and its Manajer, one tab open. Only the Supervisor tab reads IM4 (what moved since its note), and a failure there leaves its sentences and the tabs on the page (`agent_panel._WarehouseLedger.moved_since`). |
| [material](material.md) | One material of one project from its need to the goods received (`project` and `for_material`, as`links.material_path` builds them): every PR line the MRP names for it, the quotations and PO lines raised on those, the receipts of the PO lines, and how their quantities reconcile. |
| [moves](moves.md) | Recent stock moves, of every project or of one (`project`), or the whole history of one holding: `project` with`for_material` (`links.holding_path`). |
| [receipts](receipts.md) | Every receipt of a PO line since `review.lead_time_since`, with its PO, vendor, value, and how far its PO line is billed, of every project or of one (`project`). The totals are over the project's or the whole read's, as Stock's are. |
| [review](review.md) | The state of PR and PO data in IM4, as counts, for review; no value here is estimated. |
| [stock](stock.md) | View GET yang merender halaman stok gudang (`warehouse/stock.html`) dari snapshot ERP tersimpan beserta filter proyek dan total stok. |
| [transfer_text](transfer_text.md) | The transfers as tab-separated lines, ready to paste into a spreadsheet or a message. |

# warehouse

## `warehouse.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ErpSnapshot` | One ERP read the Warehouse pages share. |

### `class warehouse.models.ErpSnapshot`

```python
class ErpSnapshot
```

**Bases:** `models.Model`

One ERP read the Warehouse pages share.

`refresh_warehouse_snapshot` writes the row from cron, and the pages read it, so a visitor does not wait for
ERP. One row per key; `payload` is the whole read, encoded by `warehouse.snapshot_store`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `key` | - | - |
| `payload` | - | - |
| `read_at` | - | - |

## `warehouse.views`

The pages of the warehouse module: stock on hand, the check before a PR, stock moves, and goods received (GR).

Every page shows the IM4 reads cron stores (`source.snapshot`, `source.receipts`, `review.counts`) and computes in
`warehouse.stock`;
only Movements reads its moves from IM4 in the request. Nothing is written anywhere. Reading the module is the only
permission it has (`MODULES`), because no page changes data.

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `check` | The materials a project needs, and where each can come from before a PR goes out. |
| `classes` | Every work group name's lead-time class and component type; a holder of `rbac.CLASSES` confirms them here. |
| `classes_confirm` | Confirm one name's class and component as given; the page it came from opens again, filters kept. |
| `insight` | The Warehouse Agent's block: its report over the three tabs, its Supervisor and its Manajer, one tab open. Only |
| `material` | One material of one project from its need to the goods received (`project` and `for_material`, as |
| `moves` | Recent stock moves, of every project or of one (`project`), or the whole history of one holding: `project` with |
| `receipts` | Every receipt of a PO line since `review.lead_time_since`, with its PO, vendor, value, and how far its PO line is |
| `review` | The state of PR and PO data in IM4, as counts, for review; no value here is estimated. |
| `stock` | - |
| `transfer_text` | The transfers as tab-separated lines, ready to paste into a spreadsheet or a message. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CLASS_SOURCES` | - | - |
| `HISTORY_START` | - | - |
| `MOVES_DAYS` | - | - |
| `PLAN_LABELS` | - | - |
| `check_table_spec` | - | - |
| `classes_table_spec` | - | - |
| `lead_table_spec` | - | - |
| `logger` | - | - |
| `moves_table_spec` | - | - |
| `pasted_table_spec` | - | - |
| `pr_po_table_spec` | - | - |
| `receipts_table_spec` | - | - |
| `stock_table_spec` | - | - |
| `transaction_table_spec` | - | - |
| `vendor_lead_table_spec` | - | - |

### `warehouse.views.check`

```python
def warehouse.views.check(request)
```

The materials a project needs, and where each can come from before a PR goes out.

The needs come from the project's MRP lines in IM4, or from a pasted list of codes and
quantities for a project IM4 has no MRP for. A pasted list is read from POST so a long one
does not outgrow the address.

### `warehouse.views.classes`

```python
def warehouse.views.classes(request)
```

Every work group name's lead-time class and component type; a holder of `rbac.CLASSES` confirms them here.

### `warehouse.views.classes_confirm`

```python
def warehouse.views.classes_confirm(request)
```

Confirm one name's class and component as given; the page it came from opens again, filters kept.

### `warehouse.views.insight`

```python
def warehouse.views.insight(request)
```

The Warehouse Agent's block: its report over the three tabs, its Supervisor and its Manajer, one tab open. Only
the Supervisor tab reads IM4 (what moved since its note), and a failure there leaves its sentences and the tabs on
the page (`agent_panel._WarehouseLedger.moved_since`).

### `warehouse.views.material`

```python
def warehouse.views.material(request)
```

One material of one project from its need to the goods received (`project` and `for_material`, as
`links.material_path` builds them): every PR line the MRP names for it, the quotations and PO lines raised on those,
the receipts of the PO lines, and how their quantities reconcile.

### `warehouse.views.moves`

```python
def warehouse.views.moves(request)
```

Recent stock moves, of every project or of one (`project`), or the whole history of one holding: `project` with
`for_material` (`links.holding_path`).

### `warehouse.views.receipts`

```python
def warehouse.views.receipts(request)
```

Every receipt of a PO line since `review.lead_time_since`, with its PO, vendor, value, and how far its PO line is
billed, of every project or of one (`project`). The totals are over the project's or the whole read's, as Stock's
are.

### `warehouse.views.review`

```python
def warehouse.views.review(request)
```

The state of PR and PO data in IM4, as counts, for review; no value here is estimated.

`project` narrows it to one project, the same parameter Rencana Pengadaan takes, so the tabs carry it across.
A project without PR in IM4 gets no counts rather than the whole of IM4's under its name.

### `warehouse.views.stock`

```python
def warehouse.views.stock(request)
```

### `warehouse.views.transfer_text`

```python
def warehouse.views.transfer_text(plan, project) -> str
```

The transfers as tab-separated lines, ready to paste into a spreadsheet or a message.

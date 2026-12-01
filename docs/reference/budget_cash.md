# budget_cash

## `budget_cash.models`

Control account proyek beserta komitmen dan realisasinya per bulan.

Rancangan lengkapnya di `md_files/budget-cash-project.md`. Yang disimpan di sini
cuma yang tidak bisa dihitung ulang dari model lain di Cockpit: baris IPP dari
ERP (identitas dan nilai anggarannya) dan agregat bulanan dokumen pembelian yang
dibebankan ke sana. Dokumen per baris (PO, vendor bill) **tidak** disalin; repo
ini tidak menyimpan mirror tabel ERP (`md_files/data_integration.md`).

Current budget, headroom, dan EAC tidak punya kolom: semuanya turunan dari angka
di bawah dan dihitung di `budget_cash/services.py`, supaya tidak ada kolom turunan
yang basi.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ControlAccount` | Satu baris IPP (`budget_lines`) di budget aktif, atau wadah dokumen yang belum terpetakan. |
| `ControlAccountMonth` | Komitmen dan realisasi satu control account dalam satu bulan (WIB). |
| `MaterialNeed` | One material of an IPP line's material take-off (MTO), against what has been ordered and received for it. |

### `class budget_cash.models.ControlAccount`

```python
class ControlAccount
```

**Bases:** `models.Model`

Satu baris IPP (`budget_lines`) di budget aktif, atau wadah dokumen yang belum terpetakan.

Satu baris IPP di ERP berisi satu pekerjaan WBS dengan satu pos biaya, jadi
baris itu yang jadi unit kontrol. Dokumen yang tidak bisa ditempelkan ke baris
IPP mana pun tidak dibagi ke baris lain: ia ditampung di wadah `unallocated_wbs`
(punya WBS, tapi WBS itu punya lebih dari satu baris IPP atau tidak punya sama
sekali) atau `unallocated_project` (tanpa WBS). Membaginya prorata akan
mengubah angka overrun baris lain, dan itu keputusan Project Control.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `KIND_CHOICES` | - | - |
| `KIND_IPP_LINE` | - | - |
| `KIND_UNALLOCATED_PROJECT` | - | - |
| `KIND_UNALLOCATED_WBS` | - | - |
| `addition_idr` | - | - |
| `code` | - | - |
| `description` | - | - |
| `erp_budget_id` | - | - |
| `erp_budget_line_id` | - | - |
| `erp_used_idr` | - | - |
| `erp_wbs_id` | - | - |
| `ipp_idr` | - | - |
| `is_sample` | `bool` | Sits on a WBS node a seeder made (`seed_budget_cash_demo`): no ERP record behind it to read. |
| `is_unallocated` | `bool` | - |
| `kind` | - | - |
| `label` | `str` | - |
| `objects` | - | - |
| `project` | - | - |
| `switched_idr` | - | - |
| `synced_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `attach_wbs_nodes` | Fill `wbs_node` of `accounts`, all of project `project_id`, from one query. |
| `wbs_node` | The WBS node of this project whose ERP id is `erp_wbs_id`, or None until the WBS sync brought it. |

##### `attach_wbs_nodes`

```python
def attach_wbs_nodes(project_id, accounts)
```

Fill `wbs_node` of `accounts`, all of project `project_id`, from one query.

##### `wbs_node`

```python
def wbs_node()
```

The WBS node of this project whose ERP id is `erp_wbs_id`, or None until the WBS sync brought it.

Read, never stored: the WBS sync drops and remakes nodes between two budget syncs, and a stored link went
stale or null while the id still named the node. A list fills it for every row at once (`attach_wbs_nodes`).

### `class budget_cash.models.ControlAccountMonth`

```python
class ControlAccountMonth
```

**Bases:** `models.Model`

Komitmen dan realisasi satu control account dalam satu bulan (WIB).

Committed = nilai baris PO yang disetujui, pada bulan PO disetujui (atau dibuat,
kalau tanggal persetujuannya kosong). Actual = baris vendor bill ter-posting,
pada bulan tanggal bill-nya; refund mengurangi. Diganti utuh per proyek tiap
ETL jalan, karena dokumen bisa berpindah bulan atau baris IPP.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_idr` | - | - |
| `committed_idr` | - | - |
| `control_account` | - | - |
| `month` | - | - |
| `objects` | - | - |

### `class budget_cash.models.MaterialNeed`

```python
class MaterialNeed
```

**Bases:** `models.Model`

One material of an IPP line's material take-off (MTO), against what has been ordered and received for it.

Not a copy of an ERP table, which this repo does not keep: the ERP holds the
need (MTO), the request (PR), the order (PO), and the receipt apart, joined only
by foreign keys, and has this line in no table of its own. The ETL builds it from that
chain (`budget_cash/materials.py`) and replaces a project's whole set on every
run, as it does `ControlAccountMonth`. Lateness, price per ton, and the
forecast are not stored: they depend on the day the page is read.

Quantities are in the unit the PO lines use, which the MTO holds as its second
unit. Weight is kept only when the MTO counts the material in kg.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `advice` | - | - |
| `control_account` | - | - |
| `days_late` | - | - |
| `days_past_due` | - | - |
| `due_on` | - | - |
| `erp_mto_line_id` | - | - |
| `last_ordered_on` | - | - |
| `last_received_on` | - | - |
| `missing_kg` | - | - |
| `name` | - | - |
| `needed_on` | - | - |
| `objects` | - | - |
| `order_by` | - | - |
| `ordered_idr` | - | - |
| `ordered_qty` | - | - |
| `other_unit_lines` | - | - |
| `over` | - | - |
| `overdue` | - | Past `due_on` with some of it not yet received; False until `materials.MaterialPicture` has dated it. |
| `planned_kg` | - | - |
| `planned_price` | - | - |
| `planned_qty` | - | - |
| `planned_t` | - | - |
| `priced_qty` | - | - |
| `procurement_stage` | - | - |
| `received_qty` | - | - |
| `short_qty` | - | - |
| `unit` | - | - |
| `unit_price` | - | Rupiah per purchase unit: what its PO lines paid, else the MTO's own price; None when neither has one. |
| `unreceived_qty` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `kg` | `quantity` in the purchase unit as kg, by this line's own weight per unit; None without a weight. |

##### `kg`

```python
def kg(quantity)
```

`quantity` in the purchase unit as kg, by this line's own weight per unit; None without a weight.

## `budget_cash.services`

Rumus Budget and Cash, dan sambungannya ke Cash Flow dan AP. Tidak ada yang ditulis ke database.

RUMUS (`md_files/budget-cash-project.md` §5)
---------------------------------------------

* Current budget (CB) = IPP + addition + switched.
* Headroom = CB - committed. Negatif = komitmen melewati anggaran.
* ETC = max(CB - actual, committed - actual); EAC = actual + ETC. Di irisan ini EAC
  adalah **batas bawah**: ia sama dengan CB kecuali komitmen sudah melewatinya.
  Prakiraan sungguhan butuh ETC dari PM dan kurva-S, yang belum ada.
* Ramalan akhir per baris IPP (`AccountRow.forecast`): semua PO yang disetujui ditambah
  berat material yang masih kurang dikali harga beli per ton sejauh ini. Rumus dan
  asal angkanya di `budget_cash/materials.py`.
* Wadah unallocated tidak punya CB, jadi tidak ikut EAC maupun headroom proyek;
  ia ditampilkan terpisah. Dokumennya milik control account yang belum diketahui,
  dan menjumlahkannya ke EAC bisa menghitung dua kali budget yang sama.

SAMBUNGAN KE MODUL LAIN, TANPA MENARIK ERP LAGI
------------------------------------------------

* Kas aktual dan rencana kas yang diketik Treasury: `finance.CashFlowEntry`. Kas
  keluar milik proyek lewat `cost_centre`, kas masuk lewat `revenue_centre`
  (`md_files/etl-cashflow-pemetaan.md`).
* Rencana kas keluar dari hutang yang sudah dicatat: `APEntry.unpaid_by_day`, yaitu
  sisa yang belum dibayar pada tanggal jatuh tempo cicilannya.
* Proyek di Cash Flow dan AP dikenali lewat **kode** proyek dari kolom Reference
  pembayaran, sedangkan biaya di sini lewat `project_id` dokumen. Keduanya bisa
  berselisih; dibandingkan apa adanya, tidak disamakan.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AccountRow` | - |
| `CashMonth` | - |
| `CashPicture` | - |
| `FieldFill` | - |
| `IppWbsLine` | - |
| `PlanColumn` | One column of the monthly material plan: the months from `first` to `last`, or the undated. |
| `ProjectFigures` | - |
| `StageGroup` | The materials not yet all received at one procurement step, as `(AccountRow, MaterialNeed)`. |
| `WbsFill` | - |
| `WbsGroup` | - |
| `WbsPicture` | - |

| Function | Ringkasan |
| :--- | :--- |
| `ap_due_by_month` | `({month: IDR}, unpaid total, open AP count, APs skipped for lack of a rate)` for one project code. |
| `cash_flows_by_project` | `{(direction, lower-case code): [(date, amount, currency, is_actual, updated)]}` for these project codes. |
| `cash_picture` | `cash_flows` is `cash_flows_by_project` of the codes of the projects a page draws, read once for all of them. |
| `current_budget` | - |
| `eac_floor` | - |
| `pct` | - |
| `project_figures` | - |
| `projects_with_accounts` | - |
| `wbs_gaps` | The judgements an IPP line's WBS node cannot support yet, in the order the tab lists them. |
| `wbs_picture` | How much of the project's WBS is filled in the ERP, as the last WBS sync stored it, and what |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `FORECAST_MONTHS` | - | - |
| `GAP_LATE` | - | - |
| `GAP_PROGRESS` | - | - |
| `GAP_TIMING` | - | - |
| `UNALLOCATED_ALERT_PCT` | - | - |
| `WBS_FIELDS` | - | - |
| `ZERO` | - | - |

### `class budget_cash.services.AccountRow`

```python
class AccountRow(account: ControlAccount, committed: Decimal, actual: Decimal, cb: Decimal | None = None, headroom: Decimal | None = None, eac: Decimal | None = None, materials: object = None)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `account` | `ControlAccount` | - |
| `actual` | `Decimal` | - |
| `cb` | `Decimal \| None` | - |
| `committed` | `Decimal` | - |
| `eac` | `Decimal \| None` | - |
| `etc` | `Decimal \| None` | Cost to end: what the line is still expected to cost, on top of what was billed. |
| `forecast` | `Decimal \| None` | - |
| `forecast_over` | `bool` | - |
| `headroom` | `Decimal \| None` | - |
| `materials` | `object` | - |
| `overcommitted` | `bool` | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `etc_by_month` | `etc` spread evenly over the months its WBS node is scheduled, from this month on; None holds the unscheduled. |

##### `etc_by_month`

```python
def etc_by_month(today: date) -> dict[date | None, Decimal]
```

`etc` spread evenly over the months its WBS node is scheduled, from this month on; None holds the unscheduled.

A node already past its end puts the rest in this month. The ERP plans no rupiah per month, so this is
an estimate of this page, like `MaterialPicture.planned_by_month`.

### `class budget_cash.services.CashMonth`

```python
class CashMonth(month: date, in_actual: Decimal = ZERO, out_actual: Decimal = ZERO, in_plan: Decimal = ZERO, out_plan: Decimal = ZERO, in_plan_ahead: Decimal = ZERO, out_plan_ahead: Decimal = ZERO, out_ap_due: Decimal = ZERO, net_position: Decimal | None = None, is_forecast: bool = False)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `in_actual` | `Decimal` | - |
| `in_plan` | `Decimal` | - |
| `in_plan_ahead` | `Decimal` | - |
| `is_forecast` | `bool` | - |
| `month` | `date` | - |
| `net_position` | `Decimal \| None` | - |
| `out_actual` | `Decimal` | - |
| `out_ap_due` | `Decimal` | - |
| `out_plan` | `Decimal` | - |
| `out_plan_ahead` | `Decimal` | - |

### `class budget_cash.services.CashPicture`

```python
class CashPicture(months: list[CashMonth], position_today: Decimal, ap_unpaid: Decimal, ap_open_entries: int, ap_skipped_no_rate: int, lowest_forecast: Decimal | None, first_negative: date | None, cash_rows_without_rate: int, last_cash_update: object = None)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ap_open_entries` | `int` | - |
| `ap_skipped_no_rate` | `int` | - |
| `ap_unpaid` | `Decimal` | - |
| `cash_rows_without_rate` | `int` | - |
| `first_negative` | `date \| None` | - |
| `last_cash_update` | `object` | - |
| `lowest_forecast` | `Decimal \| None` | - |
| `months` | `list[CashMonth]` | - |
| `position_today` | `Decimal` | - |

### `class budget_cash.services.FieldFill`

```python
class FieldFill(key: str, label: str, filled: int, total: int, one_date: bool = False)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `filled` | `int` | - |
| `key` | `str` | - |
| `label` | `str` | - |
| `one_date` | `bool` | - |
| `state` | `str` | Every node, no node, or some: no percentage line is drawn here, that is the lead's call. |
| `total` | `int` | - |

### `class budget_cash.services.IppWbsLine`

```python
class IppWbsLine(account: ControlAccount, cb: Decimal, gaps: list[str])
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `account` | `ControlAccount` | - |
| `cb` | `Decimal` | - |
| `gaps` | `list[str]` | - |
| `node` | - | - |
| `used_pct` | `Decimal \| None` | The ERP's used amount over this line's budget: the percentage the ERP's WBS screen shows |

### `class budget_cash.services.PlanColumn`

```python
class PlanColumn(label: str = '', first: date | None = None, last: date | None = None, undated: bool = False, total: bool = False, title: str = '')
```

One column of the monthly material plan: the months from `first` to `last`, or the undated.

A month column has one month at both ends and no label, so the page writes the month.
An open end reaches every month on that side.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `first` | `date \| None` | - |
| `label` | `str` | - |
| `last` | `date \| None` | - |
| `title` | `str` | - |
| `total` | `bool` | - |
| `undated` | `bool` | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `amount` | What `spread` (`{month: rupiah}`, None for the undated) holds in this column; None when nothing. |

##### `amount`

```python
def amount(spread: dict) -> Decimal | None
```

What `spread` (`{month: rupiah}`, None for the undated) holds in this column; None when nothing.

### `class budget_cash.services.ProjectFigures`

```python
class ProjectFigures(groups: list[WbsGroup], project_bucket: AccountRow | None, rows: list[AccountRow], last_sync: object = None)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual` | - | - |
| `adjustments` | - | - |
| `budgeted` | - | - |
| `cb` | - | - |
| `committed` | - | - |
| `eac` | - | - |
| `etc` | - | - |
| `etc_from_forecast` | - | - |
| `etc_months` | `list[tuple[date \| None, Decimal]]` | The cost to end of the project by month, earliest first and the unscheduled last. |
| `forecast_over` | - | - |
| `groups` | `list[WbsGroup]` | - |
| `headroom` | - | - |
| `ipp` | - | - |
| `last_sync` | `object` | - |
| `material_cb` | - | - |
| `material_headroom` | - | - |
| `material_line_count` | - | - |
| `material_planned_t` | - | - |
| `material_rows` | - | - |
| `material_short_t` | - | - |
| `material_unfilled` | - | - |
| `materials_weighed` | - | - |
| `next_orders` | - | Every material still short, PO due soonest first: overdue ones lead by being earliest, undated ones close. |
| `order_now` | - | - |
| `overcommitted` | - | - |
| `plan_columns` | `list[PlanColumn]` | January of this year to December of next, each year closed by its total. |
| `planned_by_month` | - | - |
| `planned_total` | - | - |
| `project_bucket` | `AccountRow \| None` | - |
| `received_in_full` | - | - |
| `rows` | `list[AccountRow]` | - |
| `stages` | `list[StageGroup]` | `unreceived` split by the step each is at, in the order the steps happen, so the steps add up to the list. |
| `unallocated_committed` | - | - |
| `unallocated_pct` | - | - |
| `unreceived` | - | Every material not yet all received, soonest due first: overdue ones lead by being earliest, undated ones close. |
| `vac` | - | - |
| `without_materials` | - | - |

### `class budget_cash.services.StageGroup`

```python
class StageGroup(stage: ProcurementStage, pairs: list)
```

The materials not yet all received at one procurement step, as `(AccountRow, MaterialNeed)`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `late` | - | Past the PO deadline while short, or past the day of need once ordered in full (`MaterialNeed.overdue`). |
| `pairs` | `list` | - |
| `stage` | `ProcurementStage` | - |

### `class budget_cash.services.WbsFill`

```python
class WbsFill(total: int, fields: list[FieldFill])
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `fields` | `list[FieldFill]` | - |
| `total` | `int` | - |

### `class budget_cash.services.WbsGroup`

```python
class WbsGroup(code: str, name: str, rows: list[AccountRow] = list(), node: object = None)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual` | - | - |
| `cb` | - | - |
| `code` | `str` | - |
| `committed` | - | - |
| `eac` | - | - |
| `earned` | - | The current budget times the WBS progress: the value of the work done so far. |
| `etc` | - | - |
| `has_actuals` | - | - |
| `headroom` | - | - |
| `line_count` | - | - |
| `material_cb` | - | - |
| `material_rows` | - | - |
| `name` | `str` | - |
| `needs_attention` | - | - |
| `node` | `object` | - |
| `planned_by_month` | - | - |
| `planned_total` | - | - |
| `rows` | `list[AccountRow]` | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `etc_by_month` | - |

##### `etc_by_month`

```python
def etc_by_month(today)
```

### `class budget_cash.services.WbsPicture`

```python
class WbsPicture(ipp: WbsFill, every: WbsFill, lines: list[IppWbsLine])
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `every` | `WbsFill` | - |
| `field_rows` | - | - |
| `gapped` | - | - |
| `gapped_cb` | `Decimal` | - |
| `ipp` | `WbsFill` | - |
| `lines` | `list[IppWbsLine]` | - |
| `total_cb` | `Decimal` | - |

### `budget_cash.services.ap_due_by_month`

```python
def budget_cash.services.ap_due_by_month(code: str, today: date, rates) -> tuple[dict[date, Decimal], Decimal, int, int]
```

`({month: IDR}, unpaid total, open AP count, APs skipped for lack of a rate)` for one project code.

An AP charged to several projects is split evenly between them, the share the
AP module itself uses until a per-project amount exists (`APEntryProject`).

### `budget_cash.services.cash_flows_by_project`

```python
def budget_cash.services.cash_flows_by_project(codes) -> dict
```

`{(direction, lower-case code): [(date, amount, currency, is_actual, updated)]}` for these project codes.

The rows `cash_picture` reads, for all of the projects in two queries, so a page that draws many does not ask per
project. By the project of the entry, not by its center: a center holds a KPB, and a KPB serves many projects, so
the code of the center names no project.

### `budget_cash.services.cash_picture`

```python
def budget_cash.services.cash_picture(project, today: date | None = None, rates=None, cash_flows=None) -> CashPicture
```

`cash_flows` is `cash_flows_by_project` of the codes of the projects a page draws, read once for all of them.

### `budget_cash.services.current_budget`

```python
def budget_cash.services.current_budget(ipp: Decimal, addition: Decimal, switched: Decimal) -> Decimal
```

### `budget_cash.services.eac_floor`

```python
def budget_cash.services.eac_floor(cb: Decimal, committed: Decimal, actual: Decimal) -> Decimal
```

### `budget_cash.services.pct`

```python
def budget_cash.services.pct(part: Decimal, whole: Decimal) -> Decimal | None
```

### `budget_cash.services.project_figures`

```python
def budget_cash.services.project_figures(project) -> ProjectFigures
```

### `budget_cash.services.projects_with_accounts`

```python
def budget_cash.services.projects_with_accounts()
```

### `budget_cash.services.wbs_gaps`

```python
def budget_cash.services.wbs_gaps(node, one_date: bool, today: date) -> list[str]
```

The judgements an IPP line's WBS node cannot support yet, in the order the tab lists them.

Timing needs planned dates that differ between nodes; progress against spend needs a progress
figure; lateness needs an actual start once the planned start has passed (a node not yet due
to start owes none). A line without a node supports none of them.

### `budget_cash.services.wbs_picture`

```python
def budget_cash.services.wbs_picture(project, today: date | None = None) -> WbsPicture
```

How much of the project's WBS is filled in the ERP, as the last WBS sync stored it, and what
each IPP line cannot be judged on because of it.

## `budget_cash.views`

Halaman Budget and Cash: portfolio proyek, dan satu halaman per proyek bertab.

Semua angka datang dari `budget_cash/services.py`; view ini cuma memilih tab dan
menyusun kotak angka. Akses per modul dijaga `AppAccessMiddleware` lewat namespace
URL `budget_cash`, jadi tidak ada penjaga tambahan di sini.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Alert` | - |
| `Tile` | One box of the figure strip, drawn by the shared health tile (design doc 18 §3). |

| Function | Ringkasan |
| :--- | :--- |
| `account_document_lines` | The PO and vendor bill lines of one control account, read live from the ERP, for its drawer. |
| `account_documents` | Drawer for one control account: its figures and materials from the last sync, at once. |
| `may_see_sync` | Who sees how the scheduled sync last ended: the people who run every other ERP sync, as the WBS sync does. |
| `portfolio` | - |
| `project_detail` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ALERT_FORECAST_OVER` | - | - |
| `ALERT_OVERCOMMITTED` | - | - |
| `STATE_LABELS` | - | - |
| `TABS` | - | - |
| `logger` | - | - |

### `class budget_cash.views.Alert`

```python
class Alert(severity: str, title: str)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `severity` | `str` | - |
| `title` | `str` | - |

### `class budget_cash.views.Tile`

```python
class Tile(key: str, label: str, value: str, sub: str, state: str, basis: str, href: str)
```

One box of the figure strip, drawn by the shared health tile (design doc 18 §3).

`href` in place of an in-page anchor, because only the active tab's panel is rendered.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `basis` | `str` | - |
| `has_bar` | - | - |
| `href` | `str` | - |
| `key` | `str` | - |
| `label` | `str` | - |
| `state` | `str` | - |
| `state_label` | `str` | - |
| `sub` | `str` | - |
| `value` | `str` | - |

### `budget_cash.views.account_document_lines`

```python
def budget_cash.views.account_document_lines(request, account_id)
```

The PO and vendor bill lines of one control account, read live from the ERP, for its drawer.

### `budget_cash.views.account_documents`

```python
def budget_cash.views.account_documents(request, account_id)
```

Drawer for one control account: its figures and materials from the last sync, at once.

Its PO and vendor bill lines are read live from the ERP, which can take long, so
the drawer names where they come from and the page fetches them after it.

### `budget_cash.views.may_see_sync`

```python
def budget_cash.views.may_see_sync(user)
```

Who sees how the scheduled sync last ended: the people who run every other ERP sync, as the WBS sync does.

### `budget_cash.views.portfolio`

```python
def budget_cash.views.portfolio(request)
```

### `budget_cash.views.project_detail`

```python
def budget_cash.views.project_detail(request, project_id)
```

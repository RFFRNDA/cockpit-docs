# project_finance

## `project_finance.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BODNote` | - |
| `CostItem` | One budget line of a project, tracked through the nodes of its workflow template. |
| `EVMSnapshot` | Cumulative planned value, earned value and cost of one cost item up to a date. |
| `MilestoneComparison` | - |
| `PillarType` | - |
| `StageType` | - |
| `WorkflowCondition` | - |
| `WorkflowHistory` | - |
| `WorkflowInstance` | The workflow one cost item follows. Where it stands is ``cost_item.actual_step``. |
| `WorkflowNode` | - |
| `WorkflowRole` | - |
| `WorkflowTask` | One node of one item's workflow. It is done when ``actual_finish`` is set. |
| `WorkflowTemplate` | - |
| `WorkflowTransition` | - |

### `class project_finance.models.BODNote`

```python
class BODNote
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `cost_item` | - | - |
| `created_at` | - | - |
| `creator` | - | - |
| `note` | - | - |
| `updated_at` | - | - |

### `class project_finance.models.CostItem`

```python
class CostItem
```

**Bases:** `models.Model`

One budget line of a project, tracked through the nodes of its workflow template.

Stored here: what was typed or picked for the item. Derived on read: the
planned step (from the dates and the template's weights), both progress
figures, and the stage (from the actual step's node). They used to be
columns refreshed by ``save()``, so editing a template went stale on every
item that was not saved again.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual` | - | - |
| `actual_progress` | - | - |
| `actual_quantity` | - | - |
| `actual_step` | - | - |
| `cash_bridge_classification` | - | - |
| `cost_per_unit` | - | - |
| `name` | - | - |
| `name_override` | - | - |
| `pillar` | - | - |
| `pillar_class` | - | - |
| `pl_classification` | - | - |
| `planned` | - | - |
| `planned_progress` | - | - |
| `planned_step` | - | - |
| `planned_step_override` | - | - |
| `procurement_start` | - | - |
| `procurement_start_override` | - | - |
| `project` | - | - |
| `purchasing_plan` | - | - |
| `quantity` | - | - |
| `sequence_used_target_date` | - | - |
| `sequence_used_target_date_override` | - | - |
| `sequence_used_target_event` | - | - |
| `sequence_used_target_event_override` | - | - |
| `stage` | - | - |
| `wbs_element` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `calculate_planned_progress_at_date` | - |
| `calculate_progress_from_milestones` | Cumulative weight up to ``target_step``. ``nodes``, when given, are the nodes of its workflow. |
| `get_milestone_for_progress` | - |
| `get_or_create_workflow_instance` | - |
| `get_planned_dates` | - |
| `initialize_planned_milestone_dates` | Populates the planned_date column for all milestones related to this cost item's workflow |
| `planned_step_at` | The last node whose weight-spread planned date is on or before ``target_date``. |
| `read_progress` | ``{item.pk: (planned_step, planned_progress, actual_progress)}`` for many items. |
| `save` | - |
| `workflow_nodes` | Nodes of the active template this item follows, in sequence. |

##### `calculate_planned_progress_at_date`

```python
def calculate_planned_progress_at_date(target_date, nodes=None)
```

##### `calculate_progress_from_milestones`

```python
def calculate_progress_from_milestones(target_step, nodes=None)
```

Cumulative weight up to ``target_step``. ``nodes``, when given, are the nodes of its workflow.

##### `get_milestone_for_progress`

```python
def get_milestone_for_progress(progress_pct)
```

##### `get_or_create_workflow_instance`

```python
def get_or_create_workflow_instance()
```

##### `get_planned_dates`

```python
def get_planned_dates()
```

##### `initialize_planned_milestone_dates`

```python
def initialize_planned_milestone_dates(is_new=False)
```

Populates the planned_date column for all milestones related to this cost item's workflow
using your existing cumulative weight distribution logic.

``is_new`` skips the read of existing tasks: a row inserted a moment ago has none.

##### `planned_step_at`

```python
def planned_step_at(target_date, nodes=None)
```

The last node whose weight-spread planned date is on or before ``target_date``.

##### `read_progress`

```python
def read_progress(items, on_date, templates=None)
```

``{item.pk: (planned_step, planned_progress, actual_progress)}`` for many items.

Same values as the properties, with each template's nodes read once
instead of once per item: a hand-picked planned step wins, otherwise
the one ``on_date`` reaches. ``templates`` is a ``WorkflowTemplate.active_with_nodes``
cache the caller may share. Items need ``actual_step`` and
``planned_step_override`` loaded with them.

##### `save`

```python
def save(*args, **kwargs)
```

##### `workflow_nodes`

```python
def workflow_nodes()
```

Nodes of the active template this item follows, in sequence.

### `class project_finance.models.EVMSnapshot`

```python
class EVMSnapshot
```

**Bases:** `models.Model`

Cumulative planned value, earned value and cost of one cost item up to a date.

Per item only. A WBS figure is the sum of its items' snapshots; a WBS-level
row next to them was counted twice by any rollup that read both.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_cost` | - | - |
| `actual_milestone` | - | - |
| `cost_item` | - | - |
| `earned_value` | - | - |
| `milestone_status` | - | - |
| `planned_milestone` | - | - |
| `planned_value` | - | - |
| `snapshot_date` | - | - |
| `updated_by` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class project_finance.models.MilestoneComparison`

```python
class MilestoneComparison(cost_item: CostItem, target_date: datetime.date, planned_step: Optional[WorkflowNode], actual_step: Optional[WorkflowNode], planned_progress: float, actual_progress: float, progress_variance: float, status: str)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_progress` | `float` | - |
| `actual_step` | `Optional[WorkflowNode]` | - |
| `cost_item` | `CostItem` | - |
| `planned_progress` | `float` | - |
| `planned_step` | `Optional[WorkflowNode]` | - |
| `progress_variance` | `float` | - |
| `status` | `str` | - |
| `target_date` | `datetime.date` | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `for_date` | - |

##### `for_date`

```python
def for_date(cost_item: CostItem, target_date: datetime.date) -> MilestoneComparison
```

### `class project_finance.models.PillarType`

```python
class PillarType
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `MACHINE` | - | - |
| `MAN` | - | - |
| `MATERIAL` | - | - |
| `METHOD` | - | - |
| `MONEY` | - | - |

### `class project_finance.models.StageType`

```python
class StageType
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `IN_PRODUCTION` | - | - |
| `LOGISTICS` | - | - |
| `ON_SITE` | - | - |
| `PO_ISSUED` | - | - |
| `SPEC_LOCK` | - | - |

### `class project_finance.models.WorkflowCondition`

```python
class WorkflowCondition
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `error_message` | - | - |
| `expression` | - | - |
| `transition` | - | - |

### `class project_finance.models.WorkflowHistory`

```python
class WorkflowHistory
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `action` | - | - |
| `created_at` | - | - |
| `from_node` | - | - |
| `instance` | - | - |
| `performed_by` | - | - |
| `remarks` | - | - |
| `to_node` | - | - |

### `class project_finance.models.WorkflowInstance`

```python
class WorkflowInstance
```

**Bases:** `models.Model`

The workflow one cost item follows. Where it stands is ``cost_item.actual_step``.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `cost_item` | - | - |
| `started_at` | - | - |
| `workflow` | - | - |

### `class project_finance.models.WorkflowNode`

```python
class WorkflowNode
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `color` | - | - |
| `estimated_days` | - | - |
| `icon` | - | - |
| `name` | - | - |
| `sequence` | - | - |
| `stage` | - | - |
| `weight` | - | - |
| `workflow` | - | - |

### `class project_finance.models.WorkflowRole`

```python
class WorkflowRole
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `is_required` | - | - |
| `node` | - | - |
| `role` | - | - |

### `class project_finance.models.WorkflowTask`

```python
class WorkflowTask
```

**Bases:** `models.Model`

One node of one item's workflow. It is done when ``actual_finish`` is set.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_finish` | - | - |
| `actual_start` | - | - |
| `instance` | - | - |
| `node` | - | - |
| `planned_finish` | - | - |
| `planned_start` | - | - |

### `class project_finance.models.WorkflowTemplate`

```python
class WorkflowTemplate
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `description` | - | - |
| `is_active` | - | - |
| `name` | - | - |
| `pillar` | - | - |
| `pillar_class` | - | - |
| `version` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `active_for` | The active template of (pillar, pillar_class), falling back to the pillar's '' class. |
| `active_with_nodes` | ``(template, nodes in sequence)`` for one key, read once per key into ``cache``. |

##### `active_for`

```python
def active_for(pillar, pillar_class)
```

The active template of (pillar, pillar_class), falling back to the pillar's '' class.

##### `active_with_nodes`

```python
def active_with_nodes(pillar, pillar_class, cache)
```

``(template, nodes in sequence)`` for one key, read once per key into ``cache``.

### `class project_finance.models.WorkflowTransition`

```python
class WorkflowTransition
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `auto_transition` | - | - |
| `from_node` | - | - |
| `is_active` | - | - |
| `requires_approval` | - | - |
| `to_node` | - | - |
| `transition_name` | - | - |
| `workflow` | - | - |

## `project_finance.services`

Data default project_finance.

`seed_project_finance_defaults()` dulu tinggal di `views.py`. Ia bukan seeder
data demo — pemicunya view `project_reset`, yaitu tombol "Reset Master Data"
yang memang ditekan orang — tapi tempatnya tetap salah: `views.py` mengurus
request dan response, bukan menyimpan 25 baris definisi anggaran default.

Fungsi ini menghapus seluruh CostItem proyek yang bersangkutan sebelum
mengisinya ulang, jadi pemanggilnya wajib memastikan itu memang yang diminta
penggunanya. Template workflow bawaan harus sudah terpasang lebih dulu; kalau
belum, fungsi ini berhenti dengan WorkflowTemplatesMissing alih-alih
memasangnya sendiri — lihat workflow_defaults.py.

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `seed_project_finance_defaults` | Seeds the 25 default cost items for the project, |

### `project_finance.services.seed_project_finance_defaults`

```python
def project_finance.services.seed_project_finance_defaults(project)
```

Seeds the 25 default cost items for the project,
matching the original project_finance.md specifications.
Also links to matching purchasing plans if available.

## `project_finance.views`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `add_workflow_node` | - |
| `cbs_coverage` | How full the CBS is and how the WBS lines up with it. Admin-only, read-only. |
| `cost_item_create` | - |
| `cost_item_delete` | - |
| `cost_item_update` | - |
| `dashboard` | - |
| `delete_workflow_node` | - |
| `project_reset` | - |
| `update_milestone_log` | - |
| `update_workflow_node` | - |
| `wbs_flame` | Flame chart anggaran per WBS: lebar sebanding nominal, bukan durasi. |
| `wbs_sync` | Halaman penarikan WBS dari ERP: tombol, pilihannya, dan keadaan run-nya. |
| `wbs_sync_start` | Nyalakan satu run, lalu jawab tanpa menunggunya selesai. |
| `wbs_sync_status` | - |
| `wbs_temuan_excel` | Daftar anomali WBS satu proyek sebagai workbook, untuk diserahkan. |
| `weekly_milestones` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `logger` | - | - |

### `project_finance.views.add_workflow_node`

```python
def project_finance.views.add_workflow_node(request, cost_item_id)
```

### `project_finance.views.cbs_coverage`

```python
def project_finance.views.cbs_coverage(request)
```

How full the CBS is and how the WBS lines up with it. Admin-only, read-only.

Same gate as the WBS sync page (`_boleh_tarik_erp`): the queries load the
shared ERP server, and the figures are counts, not amounts.

### `project_finance.views.cost_item_create`

```python
def project_finance.views.cost_item_create(request, project_id)
```

### `project_finance.views.cost_item_delete`

```python
def project_finance.views.cost_item_delete(request, pk)
```

### `project_finance.views.cost_item_update`

```python
def project_finance.views.cost_item_update(request, pk)
```

### `project_finance.views.dashboard`

```python
def project_finance.views.dashboard(request, project_id=None)
```

### `project_finance.views.delete_workflow_node`

```python
def project_finance.views.delete_workflow_node(request, cost_item_id, node_id)
```

### `project_finance.views.project_reset`

```python
def project_finance.views.project_reset(request, project_id)
```

### `project_finance.views.update_milestone_log`

```python
def project_finance.views.update_milestone_log(request, cost_item_id, milestone_id)
```

### `project_finance.views.update_workflow_node`

```python
def project_finance.views.update_workflow_node(request, cost_item_id, node_id)
```

### `project_finance.views.wbs_flame`

```python
def project_finance.views.wbs_flame(request, project_id=None)
```

Flame chart anggaran per WBS: lebar sebanding nominal, bukan durasi.

Seluruh halaman dirender server, dan itu keputusan bukan kelalaian. Zoom ke
sebuah cabang adalah tautan biasa (`?root=<id>`), bukan permintaan yang
datang belakangan -- jadi tidak ada permukaan yang isinya menyusul, dan
aturan pemuatan lazy (`md_files/design/07-pemuatan-lazy.md`) tidak punya
apa pun untuk diatur di sini. Payload-nya tetap terbatas karena yang dikirim
cuma yang tergambar: `build_flame` memotong di `KEDALAMAN_BAWAAN` level dan
menggabungkan slot yang lebih sempit dari satu piksel.

### `project_finance.views.wbs_sync`

```python
def project_finance.views.wbs_sync(request)
```

Halaman penarikan WBS dari ERP: tombol, pilihannya, dan keadaan run-nya.

Halaman sendiri, bukan kartu di halaman bagan, dan itu keputusan sadar.
Halaman bagan dibuka orang untuk **membaca**; kontrol yang menulis ulang
seluruh tabel WBS tidak pantas berdiri satu kartu dari angka yang sedang
dibaca. Bentuk yang sama sudah dipakai finance: halaman cash schedule-nya
bersih, tombol sync-nya duduk di halaman import.

### `project_finance.views.wbs_sync_start`

```python
def project_finance.views.wbs_sync_start(request)
```

Nyalakan satu run, lalu jawab tanpa menunggunya selesai.

### `project_finance.views.wbs_sync_status`

```python
def project_finance.views.wbs_sync_status(request)
```

### `project_finance.views.wbs_temuan_excel`

```python
def project_finance.views.wbs_temuan_excel(request, project_id)
```

Daftar anomali WBS satu proyek sebagai workbook, untuk diserahkan.

Berkas, bukan halaman: yang menerimanya orang produksi yang memegang WBS-nya
dan yang memberi wewenang memo Finance, dan keduanya bekerja di luar
aplikasi ini. Kolomnya memuat kode dan nama apa adanya supaya barisnya bisa
dicari langsung di ERP.

### `project_finance.views.weekly_milestones`

```python
def project_finance.views.weekly_milestones(request, project_id)
```

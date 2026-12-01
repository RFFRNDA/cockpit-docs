# ceo_direction

## `ceo_direction.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CeoComment` | - |
| `CommentReply` | - |
| `ProcessStage` | - |
| `ProgressReport` | - |
| `StrategicDirection` | - |

| Function | Ringkasan |
| :--- | :--- |
| `initialize_lifecycles` | Create the lifecycle stages of every element in `elements` that has none: one read, then writes for those only. |
| `latest_report_progress` | Cumulative progress of the latest of `reports`, 0 when there is none. |
| `with_latest_completed_stage` | Annotate a StrategicDirection queryset so latest_completed_stage needs no query per row. |
| `with_progress` | Annotate a StrategicDirection queryset so `progress` needs no query per row. |

### `class ceo_direction.models.CeoComment`

```python
class CeoComment
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `comment` | - | - |
| `created_at` | - | - |
| `element` | - | - |
| `updated_at` | - | - |

### `class ceo_direction.models.CommentReply`

```python
class CommentReply
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `ceo_comment` | - | - |
| `created_at` | - | - |
| `reply` | - | - |
| `updated_at` | - | - |

### `class ceo_direction.models.ProcessStage`

```python
class ProcessStage
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `completed_date` | - | - |
| `element` | - | - |
| `last_updated` | - | - |
| `notes` | - | - |
| `stage_name` | - | - |
| `status` | - | - |

### `class ceo_direction.models.ProgressReport`

```python
class ProgressReport
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `current_progress` | - | - |
| `element` | - | - |
| `notes` | - | - |
| `progress_increment` | - | - |
| `report_date` | - | - |
| `reported_by` | - | - |

### `class ceo_direction.models.StrategicDirection`

```python
class StrategicDirection
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_cost` | - | - |
| `actual_end_date` | - | - |
| `actual_start_date` | - | - |
| `budgeted_cost` | - | - |
| `category` | - | - |
| `component_name` | - | - |
| `critical_path` | - | - |
| `health_status` | - | - |
| `latest_completed_stage` | - | - |
| `lead_engineer` | - | - |
| `material_status` | - | - |
| `plan_end_date` | - | - |
| `plan_start_date` | - | - |
| `progress` | - | Completion percentage: the cumulative progress of the latest report, 0 before any. |
| `quality_clear` | - | - |
| `task_id` | - | - |
| `weightage` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `file_report` | Save `report` on this direction with its cumulative progress, the increment applied and clamped to 0-100. |
| `initialize_lifecycle` | - |

##### `file_report`

```python
def file_report(report)
```

Save `report` on this direction with its cumulative progress, the increment applied and clamped to 0-100.

The direction row is locked first, so two reports filed together are
applied one after the other instead of both starting from the same number.

##### `initialize_lifecycle`

```python
def initialize_lifecycle()
```

### `ceo_direction.models.initialize_lifecycles`

```python
def ceo_direction.models.initialize_lifecycles(elements)
```

Create the lifecycle stages of every element in `elements` that has none: one read, then writes for those only.

`ShipElement.initialize_lifecycle` is the one-element case of this.

### `ceo_direction.models.latest_report_progress`

```python
def ceo_direction.models.latest_report_progress(reports)
```

Cumulative progress of the latest of `reports`, 0 when there is none.

### `ceo_direction.models.with_latest_completed_stage`

```python
def ceo_direction.models.with_latest_completed_stage(elements)
```

Annotate a StrategicDirection queryset so latest_completed_stage needs no query per row.

### `ceo_direction.models.with_progress`

```python
def ceo_direction.models.with_progress(directions)
```

Annotate a StrategicDirection queryset so `progress` needs no query per row.

## `ceo_direction.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ElementCreateView` | - |
| `ElementDeleteView` | - |
| `ElementDetailView` | - |
| `ElementUpdateView` | - |
| `ProcessStageUpdateView` | - |
| `ReportCreateView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `ceo_comment_create` | - |
| `ceo_comment_delete` | - |
| `ceo_comment_update` | - |
| `dashboard` | - |
| `gantt_chart` | - |
| `reply_create` | - |
| `reply_delete` | - |
| `reply_update` | - |

### `class ceo_direction.views.ElementCreateView`

```python
class ElementCreateView
```

**Bases:** `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

### `class ceo_direction.views.ElementDeleteView`

```python
class ElementDeleteView
```

**Bases:** `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

### `class ceo_direction.views.ElementDetailView`

```python
class ElementDetailView
```

**Bases:** `DetailView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class ceo_direction.views.ElementUpdateView`

```python
class ElementUpdateView
```

**Bases:** `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

### `class ceo_direction.views.ProcessStageUpdateView`

```python
class ProcessStageUpdateView
```

**Bases:** `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `fields` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_valid` | - |
| `get_success_url` | - |

##### `form_valid`

```python
def form_valid(form)
```

##### `get_success_url`

```python
def get_success_url()
```

### `class ceo_direction.views.ReportCreateView`

```python
class ReportCreateView
```

**Bases:** `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `fields` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_valid` | - |
| `get_context_data` | - |
| `get_success_url` | - |

##### `form_valid`

```python
def form_valid(form)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `ceo_direction.views.ceo_comment_create`

```python
def ceo_direction.views.ceo_comment_create(request, element_id)
```

### `ceo_direction.views.ceo_comment_delete`

```python
def ceo_direction.views.ceo_comment_delete(request, comment_id)
```

### `ceo_direction.views.ceo_comment_update`

```python
def ceo_direction.views.ceo_comment_update(request, comment_id)
```

### `ceo_direction.views.dashboard`

```python
def ceo_direction.views.dashboard(request)
```

### `ceo_direction.views.gantt_chart`

```python
def ceo_direction.views.gantt_chart(request)
```

### `ceo_direction.views.reply_create`

```python
def ceo_direction.views.reply_create(request, comment_id)
```

### `ceo_direction.views.reply_delete`

```python
def ceo_direction.views.reply_delete(request, reply_id)
```

### `ceo_direction.views.reply_update`

```python
def ceo_direction.views.reply_update(request, reply_id)
```

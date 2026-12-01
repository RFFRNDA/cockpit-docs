# monitoring

## `monitoring.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Category` | - |
| `CategoryStage` | - |
| `ProcessStage` | - |
| `ProgressReport` | - |
| `ShipElement` | - |

| Function | Ringkasan |
| :--- | :--- |
| `initialize_lifecycles` | Give every element in `elements` that has no stage yet the stages of its category, in `order`. |
| `with_latest_completed_stage` | Annotate a ShipElement queryset so latest_completed_stage needs no query per row. |

### `class monitoring.models.Category`

```python
class Category
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `description` | - | - |
| `name` | - | - |

### `class monitoring.models.CategoryStage`

```python
class CategoryStage
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `category` | - | - |
| `order` | - | - |
| `stage_name` | - | - |

### `class monitoring.models.ProcessStage`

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

### `class monitoring.models.ProgressReport`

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

### `class monitoring.models.ShipElement`

```python
class ShipElement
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
| `progress` | - | - |
| `quality_clear` | - | - |
| `task_id` | - | - |
| `weightage` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `initialize_lifecycle` | - |

##### `initialize_lifecycle`

```python
def initialize_lifecycle()
```

### `monitoring.models.initialize_lifecycles`

```python
def monitoring.models.initialize_lifecycles(elements)
```

Give every element in `elements` that has no stage yet the stages of its category, in `order`.

One read for which elements have stages, and one for the stages of the
categories still missing them. An element with no category, or a category
with no `CategoryStage` rows, gets none and is asked again on the next visit.
`ShipElement.initialize_lifecycle` is the one-element case of this.

### `monitoring.models.with_latest_completed_stage`

```python
def monitoring.models.with_latest_completed_stage(elements)
```

Annotate a ShipElement queryset so latest_completed_stage needs no query per row.

## `monitoring.views`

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
| `dashboard` | - |
| `gantt_chart` | - |

### `class monitoring.views.ElementCreateView`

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

### `class monitoring.views.ElementDeleteView`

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

### `class monitoring.views.ElementDetailView`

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

### `class monitoring.views.ElementUpdateView`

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

### `class monitoring.views.ProcessStageUpdateView`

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

### `class monitoring.views.ReportCreateView`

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

### `monitoring.views.dashboard`

```python
def monitoring.views.dashboard(request)
```

### `monitoring.views.gantt_chart`

```python
def monitoring.views.gantt_chart(request)
```

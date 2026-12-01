# national_consolidator

## `national_consolidator.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ConsolidatedTask` | Proxy model to expose TaskRegister in the national_consolidator app. |
| `NationalConsolidatedProject` | - |
| `RegionChoices` | - |

### `class national_consolidator.models.ConsolidatedTask`

```python
class ConsolidatedTask
```

**Bases:** `TaskRegister`

Proxy model to expose TaskRegister in the national_consolidator app.
Allows us to create ModelForm and use in function‑based view without
altering the original Pinishi model.

### `class national_consolidator.models.NationalConsolidatedProject`

```python
class NationalConsolidatedProject
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `last_consolidated_at` | - | - |
| `notes` | - | - |
| `priority_level` | - | - |
| `project` | - | - |
| `region` | - | - |

### `class national_consolidator.models.RegionChoices`

```python
class RegionChoices
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CENTRAL` | - | - |
| `EASTERN` | - | - |
| `WESTERN` | - | - |

## `national_consolidator.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `NationalDashboardView` | - |
| `NationalGanttChartView` | - |
| `ProjectRegionUpdateView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `task_delete` | FBV to handle deleting a task. |
| `task_edit` | FBV to handle editing a task. |
| `task_list` | Function‑based view to display all tasks and handle adding a new task. |

### `class national_consolidator.views.NationalDashboardView`

```python
class NationalDashboardView
```

**Bases:** `TemplateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class national_consolidator.views.NationalGanttChartView`

```python
class NationalGanttChartView
```

**Bases:** `TemplateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class national_consolidator.views.ProjectRegionUpdateView`

```python
class ProjectRegionUpdateView
```

**Bases:** `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `fields` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `national_consolidator.views.task_delete`

```python
def national_consolidator.views.task_delete(request, pk)
```

FBV to handle deleting a task.

### `national_consolidator.views.task_edit`

```python
def national_consolidator.views.task_edit(request, pk)
```

FBV to handle editing a task.

### `national_consolidator.views.task_list`

```python
def national_consolidator.views.task_list(request)
```

Function‑based view to display all tasks and handle adding a new task.
Includes filtering by search query (q), project, and phase.

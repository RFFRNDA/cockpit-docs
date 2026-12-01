# hcm_system

## `hcm_system.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Assessment` | - |
| `AssessmentValue` | - |
| `Criterion` | - |
| `Dimension` | - |
| `Staff` | - |

### `class hcm_system.models.Assessment`

```python
class Assessment
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `GRADE_CHOICES` | - | - |
| `created_at` | - | - |
| `final_grade` | - | - |
| `staff` | - | - |
| `superordinate` | - | - |
| `updated_at` | - | - |

### `class hcm_system.models.AssessmentValue`

```python
class AssessmentValue
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `assessment` | - | - |
| `criterion` | - | - |
| `score` | - | - |

### `class hcm_system.models.Criterion`

```python
class Criterion
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `description` | - | - |
| `dimension` | - | - |
| `name` | - | - |

### `class hcm_system.models.Dimension`

```python
class Dimension
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `description` | - | - |
| `name` | - | - |

### `class hcm_system.models.Staff`

```python
class Staff
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `department` | - | - |
| `division` | - | - |
| `employee_id` | - | - |
| `name` | - | - |
| `superordinate` | - | - |
| `user` | - | - |

## `hcm_system.services`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `calculate_grade_distribution` | Calculates the forced grade distribution based on total headcount and weight model. |

### `hcm_system.services.calculate_grade_distribution`

```python
def hcm_system.services.calculate_grade_distribution(total_headcount: int, weight_model_type: int = 1) -> dict
```

Calculates the forced grade distribution based on total headcount and weight model.

## `hcm_system.views`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `assess_staff` | - |
| `batch_assessment` | - |
| `daftar_staff_dengan_filter` | Daftar staff dengan search, filter, dan halaman yang sedang terpasang. |
| `dashboard` | - |
| `dimension_edit` | - |
| `dimension_list` | - |
| `upload_dimensions` | - |
| `upload_staff_xlsx` | - |

### `hcm_system.views.assess_staff`

```python
def hcm_system.views.assess_staff(request, staff_id)
```

### `hcm_system.views.batch_assessment`

```python
def hcm_system.views.batch_assessment(request)
```

### `hcm_system.views.daftar_staff_dengan_filter`

```python
def hcm_system.views.daftar_staff_dengan_filter(request)
```

Daftar staff dengan search, filter, dan halaman yang sedang terpasang.

Daftarnya berhalaman sepuluh baris dan disaring lewat query string.
Dipulangkan ke daftar polos, penilai yang sedang menyisir satu divisi
harus menyusun ulang filternya sebelum bisa menilai staff berikutnya --
md_files/design/13-tujuan-sesudah-simpan.md.

Query string-nya boleh datang dari request: yang menentukan tujuan sudah
selesai ditentukan sebelum `?`, dan basis URL-nya dirakit `reverse()`.
Alasan lengkapnya di docstring `url_halaman_ini()`,
ship_monitor/redirects.py.

### `hcm_system.views.dashboard`

```python
def hcm_system.views.dashboard(request)
```

### `hcm_system.views.dimension_edit`

```python
def hcm_system.views.dimension_edit(request, pk)
```

### `hcm_system.views.dimension_list`

```python
def hcm_system.views.dimension_list(request)
```

### `hcm_system.views.upload_dimensions`

```python
def hcm_system.views.upload_dimensions(request)
```

### `hcm_system.views.upload_staff_xlsx`

```python
def hcm_system.views.upload_staff_xlsx(request)
```

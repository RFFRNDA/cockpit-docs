# localization

## `localization.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BodComment` | A BoD comment on exactly one issue or one request (CHECK below). |
| `BodRequest` | - |
| `Classification` | A ship classification society, e.g. BKI or LR. |
| `DocumentComment` | - |
| `MoM` | - |
| `MoMAgenda` | - |
| `Obstacle` | - |
| `Pic` | A team, division, or person without an account that can own an issue. |
| `Project` | - |
| `ProjectAiReport` | - |
| `PurchasingPlan` | - |
| `RelatedDocument` | A project document: an uploaded file, or a link when there is no file. |
| `ShipType` | What a project builds or delivers, e.g. "Floating Dock" or "Software System". |
| `SupervisorReport` | - |
| `TaskPhase` | - |
| `TaskRegister` | - |
| `Yard` | A yard or site where a project's work happens; one project may use several. |

### `class localization.models.BodComment`

```python
class BodComment
```

**Bases:** `models.Model`

A BoD comment on exactly one issue or one request (CHECK below).

Both parents CASCADE, so a comment loses its parent only by being written
without one; the comment form refuses that, and 0017 removed the rows
that already had none or two.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bod_request` | - | - |
| `comment` | - | - |
| `created_at` | - | - |
| `obstacle` | - | - |
| `project_id` | - | Project tempat komentar ini tampil, dibaca dari induknya. |
| `updated_at` | - | - |

### `class localization.models.BodRequest`

```python
class BodRequest
```

**Bases:** `ResolvedRequest`, `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STARTING_STATUS` | - | - |
| `category` | - | - |
| `description` | - | - |
| `is_resolved` | - | - |
| `project` | - | - |
| `req_number` | - | - |
| `status` | - | - |
| `target_date` | - | - |
| `title` | - | - |

### `class localization.models.Classification`

```python
class Classification
```

**Bases:** `models.Model`

A ship classification society, e.g. BKI or LR.

The name is what the seeder and people look a society up by, and there is
no code beside it, so it is the identity: unique ignoring case.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `name` | - | - |

### `class localization.models.DocumentComment`

```python
class DocumentComment
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `comment` | - | - |
| `created_at` | - | - |
| `document` | - | - |

### `class localization.models.MoM`

```python
class MoM
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `attendance` | - | - |
| `created_at` | - | - |
| `date` | - | - |
| `location` | - | - |
| `project` | - | - |
| `title` | - | - |
| `updated_at` | - | - |

### `class localization.models.MoMAgenda`

```python
class MoMAgenda
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `how` | - | - |
| `how_much` | - | - |
| `mom` | - | - |
| `what` | - | - |
| `when` | - | - |
| `who` | - | - |
| `why` | - | - |

### `class localization.models.Obstacle`

```python
class Obstacle
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `action_description` | - | - |
| `how_mitigasi` | - | - |
| `how_much_cost_risk` | - | - |
| `is_resolved` | - | - |
| `pic` | - | - |
| `pic_label` | - | - |
| `pic_user` | - | - |
| `project` | - | - |
| `what_isu` | - | - |
| `when_dampak` | - | - |
| `where_lokasi` | - | - |
| `why_akar_masalah` | - | - |

### `class localization.models.Pic`

```python
class Pic
```

**Bases:** `NamedLookup`

A team, division, or person without an account that can own an issue.

### `class localization.models.Project`

```python
class Project
```

**Bases:** `ProjectYards`, `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `classification` | - | - |
| `code` | - | - |
| `contract_value` | - | - |
| `created_at` | - | - |
| `customer` | - | - |
| `dari_im4` | - | Benar kalau baris ini ditarik dari ERP, bukan diketik atau di-seed. |
| `end_date` | - | - |
| `erp_id` | - | - |
| `erp_synced_at` | - | - |
| `erp_task_done` | - | - |
| `erp_task_late` | - | - |
| `erp_task_total` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `project_manager` | - | - |
| `remark` | - | - |
| `ship_type` | - | - |
| `start_date` | - | - |
| `status` | - | - |
| `telegram_chat_id` | - | - |
| `thumbnail` | - | - |
| `yards` | - | - |

### `class localization.models.ProjectAiReport`

```python
class ProjectAiReport
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `insights_data` | - | - |
| `model_name` | - | - |
| `project` | - | - |
| `provider` | - | - |
| `status_summary` | - | - |
| `warnings_data` | - | - |

### `class localization.models.PurchasingPlan`

```python
class PurchasingPlan
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STARTING_STATUS` | - | - |
| `lead_time` | - | - |
| `material` | - | - |
| `procurement_start` | - | - |
| `project` | - | - |
| `seq` | - | - |
| `sequence_used_target_date` | - | - |
| `sequence_used_target_event` | - | - |
| `status` | - | - |

### `class localization.models.RelatedDocument`

```python
class RelatedDocument
```

**Bases:** `models.Model`

A project document: an uploaded file, or a link when there is no file.

Its kind (`doc_type`) is read from the file's extension, or is a link; a
stored kind could say "pdf" for a spreadsheet and nothing checked it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DOC_TYPES` | - | - |
| `created_at` | - | - |
| `doc_type` | - | - |
| `file` | - | - |
| `file_extension` | - | - |
| `file_name` | - | - |
| `project` | - | - |
| `summary` | - | - |
| `title` | - | - |
| `updated_at` | - | - |
| `url_link` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_doc_type_display` | - |

##### `get_doc_type_display`

```python
def get_doc_type_display()
```

### `class localization.models.ShipType`

```python
class ShipType
```

**Bases:** `NamedLookup`

What a project builds or delivers, e.g. "Floating Dock" or "Software System".

### `class localization.models.SupervisorReport`

```python
class SupervisorReport
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `end_date` | - | - |
| `executive_summary` | - | - |
| `period` | - | - |
| `project_summaries_data` | - | - |
| `start_date` | - | - |
| `strategic_recommendations_data` | - | - |

### `class localization.models.TaskPhase`

```python
class TaskPhase
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `PHASE1` | - | - |
| `PHASE2` | - | - |
| `PHASE3` | - | - |
| `PHASE4` | - | - |
| `PHASE5` | - | - |

### `class localization.models.TaskRegister`

```python
class TaskRegister
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_mulai` | - | - |
| `actual_selesai` | - | - |
| `catatan` | - | - |
| `dari_im4` | - | - |
| `durasi` | - | - |
| `erp_id` | - | - |
| `erp_progress` | - | - |
| `erp_sequence` | - | - |
| `is_milestone` | - | - |
| `mulai` | - | - |
| `objects` | - | - |
| `phase` | - | - |
| `pic` | - | - |
| `project` | - | - |
| `selesai` | - | - |
| `tahapan` | - | - |
| `task_no` | - | - |

### `class localization.models.Yard`

```python
class Yard
```

**Bases:** `NamedLookup`

A yard or site where a project's work happens; one project may use several.

## `localization.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BodCommentDeleteView` | Delete a comment, back to the page its row form was on, else its project. |
| `BodRequestCreateView` | - |
| `BodRequestDeleteView` | - |
| `BodRequestUpdateView` | - |
| `ObstacleCreateView` | - |
| `ObstacleDeleteView` | - |
| `ObstacleUpdateView` | - |
| `ProjectCreateView` | - |
| `ProjectDeleteView` | - |
| `ProjectUpdateView` | - |
| `PulangKeProjectIni` | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| `PulangKeProjectTerkait` | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| `PurchasingPlanCreateView` | - |
| `PurchasingPlanDeleteView` | - |
| `PurchasingPlanUpdateView` | - |
| `TaskRegisterCreateView` | - |
| `TaskRegisterDeleteView` | - |
| `TaskRegisterUpdateView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `add_comment` | A BoD comment on exactly one parent; a post naming both or neither is refused (400). |
| `ai_analysis_api` | API endpoint to run AI analysis for a specific project. |
| `ai_reports_log` | View to list all generated SupervisorReport and ProjectAiReport history. |
| `dashboard` | - |
| `delete_mom_api` | - |
| `document_comment_delete` | - |
| `document_delete` | - |
| `document_list` | - |
| `document_update_summary` | - |
| `handle_telegram_update` | Processes a single Telegram update (message or callback_query). |
| `issue_tracker` | - |
| `mom_detail_api` | - |
| `project_mom` | - |
| `resolve_bod_request` | - |
| `resolve_obstacle` | - |
| `save_mom_api` | - |
| `send_project_report_to_telegram` | - |
| `send_supervisor_report_to_telegram` | - |
| `supervisor_analysis_api` | API endpoint to run Supervisor AI analysis over a specific date range or preset period (weekly/monthly). |
| `telegram_webhook` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `logger` | - | - |

### `class localization.views.BodCommentDeleteView`

```python
class BodCommentDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

Delete a comment, back to the page its row form was on, else its project.

Never from `Referer`: the confirmation page posts to its own address, so
`Referer` would name a page that answers 404 once the comment is gone. See
md_files/design/13-tujuan-sesudah-simpan.md §3.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

### `class localization.views.BodRequestCreateView`

```python
class BodRequestCreateView
```

**Bases:** `PulangKeProjectTerkait`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_valid` | - |
| `get_context_data` | - |
| `get_form` | - |
| `get_initial` | - |

##### `form_valid`

```python
def form_valid(form)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form`

```python
def get_form(form_class=None)
```

##### `get_initial`

```python
def get_initial()
```

### `class localization.views.BodRequestDeleteView`

```python
class BodRequestDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

### `class localization.views.BodRequestUpdateView`

```python
class BodRequestUpdateView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `class localization.views.ObstacleCreateView`

```python
class ObstacleCreateView
```

**Bases:** `PulangKeProjectTerkait`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_form` | - |
| `get_initial` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form`

```python
def get_form(form_class=None)
```

##### `get_initial`

```python
def get_initial()
```

### `class localization.views.ObstacleDeleteView`

```python
class ObstacleDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

### `class localization.views.ObstacleUpdateView`

```python
class ObstacleUpdateView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `class localization.views.ProjectCreateView`

```python
class ProjectCreateView
```

**Bases:** `PulangKeProjectIni`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `class localization.views.ProjectDeleteView`

```python
class ProjectDeleteView
```

**Bases:** `PulangKeProjectIni`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_success_url` | - |

##### `get_success_url`

```python
def get_success_url()
```

### `class localization.views.ProjectUpdateView`

```python
class ProjectUpdateView
```

**Bases:** `PulangKeProjectIni`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `class localization.views.PulangKeProjectIni`

```python
class PulangKeProjectIni
```

**Bases:** `PulangKeProjectTerkait`

Untuk CRUD `Project` sendiri: objeknya itu project tujuannya.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `project_id_tujuan` | - |

##### `project_id_tujuan`

```python
def project_id_tujuan()
```

### `class localization.views.PulangKeProjectTerkait`

```python
class PulangKeProjectTerkait
```

`success_url` yang menyebut project dari objek yang barusan disimpan.

Route `localization:dashboard` tidak menyebut project, dan `dashboard()` di
atas mengisi yang tidak disebut itu sendiri dengan `Project.objects.first()`
-- baris pertama menurut urutan default database, yang tidak ada
hubungannya dengan apa yang barusan disimpan. Sebagai pintu masuk modul
jawaban itu masuk akal; sebagai tujuan sesudah simpan tidak, karena di situ
project-nya justru sudah diketahui. Selama dipakai begitu, tiap penyimpanan
memindahkan pengguna ke project lain tanpa mengatakannya -- yang muncul
dashboard yang sah dan lengkap, cuma milik project lain. Duduk perkaranya
di heruwibo/pal-monitor#61.

Project tujuannya dibaca dari `self.object`, bukan dari `?project_id=`
kiriman pemanggil: tidak semua tautan mengirimnya (`task_create` dan
`plan_create` di dashboard tidak), dan yang mengirimnya bisa menunjuk
project lain daripada yang akhirnya dipilih di dalam form.

Berlaku juga untuk `DeleteView`: `get_success_url()` dipanggil **sebelum**
`self.object.delete()`, dan yang dibaca `project_id` -- kolom yang sudah ada
di objeknya, jadi tidak ada query yang berangkat ke baris yang sebentar lagi
hilang.

Seluruh FK `project` di modul ini `null=True`. Objek tanpa project tetap
butuh tujuan, dan di situ `localization:dashboard` justru jawaban yang benar
-- memang tidak ada project yang bisa disebut.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |
| `project_id_tujuan` | - |
| `url_batal` | Tujuan tombol Batal, dikirim ke template lewat `cancel_url`. |
| `url_project` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

##### `project_id_tujuan`

```python
def project_id_tujuan()
```

##### `url_batal`

```python
def url_batal()
```

Tujuan tombol Batal, dikirim ke template lewat `cancel_url`.

Halaman form punya dua jalan keluar dan keduanya harus mendarat di
tempat yang sama: Batal yang menunjuk landing modul membatalkan
sekaligus memindahkan pengguna ke project lain -- persis kerugian yang
dihindari `get_success_url()` di atas.

Selama objeknya ada, tujuannya sama persis dengan Simpan; pada
`UpdateView` dan `DeleteView` objek itu sudah terisi saat halaman
dirender. Yang tidak punya objek `CreateView`, dan di situ project
tujuannya tidak terbaca dari mana pun kecuali `?project_id=` yang
dibawa tautan Tambah di dashboard.

Bersandar pada query string di sini tidak bertabrakan dengan larangan di
md_files/design/13-tujuan-sesudah-simpan.md §3, yang berlaku untuk
tujuan **sesudah simpan**: Batal tidak menyimpan apa pun, jadi yang
dicari halaman asal pengguna, bukan induk record yang baru tersimpan.
Parameter yang tidak dikirim atau tidak berupa angka jatuh ke landing
modul, sama seperti sebelumnya.

##### `url_project`

```python
def url_project(project_id)
```

### `class localization.views.PurchasingPlanCreateView`

```python
class PurchasingPlanCreateView
```

**Bases:** `PulangKeProjectTerkait`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_valid` | - |
| `get_context_data` | - |

##### `form_valid`

```python
def form_valid(form)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class localization.views.PurchasingPlanDeleteView`

```python
class PurchasingPlanDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

### `class localization.views.PurchasingPlanUpdateView`

```python
class PurchasingPlanUpdateView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `class localization.views.TaskRegisterCreateView`

```python
class TaskRegisterCreateView
```

**Bases:** `PulangKeProjectTerkait`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `class localization.views.TaskRegisterDeleteView`

```python
class TaskRegisterDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

### `class localization.views.TaskRegisterUpdateView`

```python
class TaskRegisterUpdateView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `localization.views.add_comment`

```python
def localization.views.add_comment(request)
```

A BoD comment on exactly one parent; a post naming both or neither is refused (400).

### `localization.views.ai_analysis_api`

```python
def localization.views.ai_analysis_api(request, project_id)
```

API endpoint to run AI analysis for a specific project.

POST, bukan GET: pemanggilannya menyimpan `ProjectAiReport` baru dan
signal-nya mengirim laporan itu ke Telegram.

### `localization.views.ai_reports_log`

```python
def localization.views.ai_reports_log(request)
```

View to list all generated SupervisorReport and ProjectAiReport history.

### `localization.views.dashboard`

```python
def localization.views.dashboard(request, project_id=None)
```

### `localization.views.delete_mom_api`

```python
def localization.views.delete_mom_api(request, mom_id)
```

### `localization.views.document_comment_delete`

```python
def localization.views.document_comment_delete(request, pk)
```

### `localization.views.document_delete`

```python
def localization.views.document_delete(request, pk)
```

### `localization.views.document_list`

```python
def localization.views.document_list(request, project_id=None)
```

### `localization.views.document_update_summary`

```python
def localization.views.document_update_summary(request, pk)
```

### `localization.views.handle_telegram_update`

```python
def localization.views.handle_telegram_update(update)
```

Processes a single Telegram update (message or callback_query).

### `localization.views.issue_tracker`

```python
def localization.views.issue_tracker(request, project_id=None)
```

### `localization.views.mom_detail_api`

```python
def localization.views.mom_detail_api(request, mom_id)
```

### `localization.views.project_mom`

```python
def localization.views.project_mom(request, project_id)
```

### `localization.views.resolve_bod_request`

```python
def localization.views.resolve_bod_request(request, pk)
```

### `localization.views.resolve_obstacle`

```python
def localization.views.resolve_obstacle(request, pk)
```

### `localization.views.save_mom_api`

```python
def localization.views.save_mom_api(request, project_id)
```

### `localization.views.send_project_report_to_telegram`

```python
def localization.views.send_project_report_to_telegram(request, report_id)
```

### `localization.views.send_supervisor_report_to_telegram`

```python
def localization.views.send_supervisor_report_to_telegram(request, report_id)
```

### `localization.views.supervisor_analysis_api`

```python
def localization.views.supervisor_analysis_api(request)
```

API endpoint to run Supervisor AI analysis over a specific date range or preset period (weekly/monthly).

POST karena `query_supervisor_agent` menyimpan `SupervisorReport` baru.
Rentang tanggalnya tetap dibaca dari query string, jadi bentuk URL
yang dipanggil halaman landing tidak berubah.

### `localization.views.telegram_webhook`

```python
def localization.views.telegram_webhook(request)
```

## `localization.services`

### `localization.services.telegram_service`

Deprecated location.

This module has moved to `ai_core/services/telegram_service.py` so it can be
shared by every app's agent, not just `localization` (see
AI_AGENT_TARGET_ARCHITECTURE.md and the marketing agent rollout). Kept here
as a thin re-export shim -- the file itself can't be deleted from this
session without explicit confirmation, so this avoids two divergent copies
of the same logic. Prefer importing from `ai_core.services.telegram_service`
directly in new code; this shim can be deleted manually once nothing else
references it.

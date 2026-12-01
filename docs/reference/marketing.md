# marketing

## `marketing.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BodComment` | A BoD comment on a request to the BoD. |
| `BodRequest` | - |
| `DocumentComment` | - |
| `MoM` | - |
| `MoMAgenda` | - |
| `Obstacle` | - |
| `ObstacleComment` | A comment on an issue, from the team or from the BoD (`channel`), in the same shape as pinishi's. |
| `Pic` | A team, division, or person without an account that can own an issue. |
| `Project` | - |
| `ProjectAiReport` | First app to subclass ai_core.AiReportBase (abstract) directly -- |
| `ProjectDiscussionMessage` | Obrolan tim satu project di kartu Diskusi dashboard. |
| `PurchasingPlan` | - |
| `RelatedDocument` | A project document: an uploaded file, or a link when there is no file. |
| `ShipType` | What a project builds, e.g. "Floating Dock". |
| `TaskPhase` | - |
| `TaskRegister` | - |
| `Yard` | A yard or site where a project's work happens; one project may use several. |

### `class marketing.models.BodComment`

```python
class BodComment
```

**Bases:** `models.Model`

A BoD comment on a request to the BoD.

BoD comments on an issue are `ObstacleComment` rows on the BoD channel
(0012 moved them there): one table per thing commented on, so no row can
point at two parents or none.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bod_request` | - | - |
| `comment` | - | - |
| `created_at` | - | - |
| `project_id` | - | - |
| `updated_at` | - | - |

### `class marketing.models.BodRequest`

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

### `class marketing.models.DocumentComment`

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

### `class marketing.models.MoM`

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

### `class marketing.models.MoMAgenda`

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

### `class marketing.models.Obstacle`

```python
class Obstacle
```

**Bases:** `IssueThreads`, `models.Model`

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

### `class marketing.models.ObstacleComment`

```python
class ObstacleComment
```

**Bases:** `models.Model`

A comment on an issue, from the team or from the BoD (`channel`), in the same shape as pinishi's.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `channel` | - | - |
| `comment` | - | - |
| `created_at` | - | - |
| `obstacle` | - | - |
| `project_id` | - | - |
| `updated_at` | - | - |

### `class marketing.models.Pic`

```python
class Pic
```

**Bases:** `NamedLookup`

A team, division, or person without an account that can own an issue.

### `class marketing.models.Project`

```python
class Project
```

**Bases:** `ProjectYards`, `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `contract_value` | - | - |
| `created_at` | - | - |
| `customer` | - | - |
| `end_date` | - | - |
| `name` | - | - |
| `project_manager` | - | - |
| `remark` | - | - |
| `ship_type` | - | - |
| `start_date` | - | - |
| `status` | - | - |
| `telegram_chat_id` | - | - |
| `thumbnail` | - | - |
| `yards` | - | - |

### `class marketing.models.ProjectAiReport`

```python
class ProjectAiReport
```

**Bases:** `AiReportBase`

First app to subclass ai_core.AiReportBase (abstract) directly --
unlike localization.ProjectAiReport, which was kept standalone to avoid
touching an existing table (see AI_AGENT_TARGET_ARCHITECTURE.md §5a),
this is a brand new table so there's no migration risk. `payload` from
the abstract base is left unused here in favor of the explicit
warnings_data/insights_data columns, to keep the same query/admin
ergonomics as localization.ProjectAiReport (e.g. filtering/searching a
real JSONField column by name rather than reaching into a generic blob).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `insights_data` | - | - |
| `project` | - | - |
| `warnings_data` | - | - |

### `class marketing.models.ProjectDiscussionMessage`

```python
class ProjectDiscussionMessage
```

**Bases:** `models.Model`

Obrolan tim satu project di kartu Diskusi dashboard.

Salinan `pinishi.ProjectDiscussionMessage`. Penulis FK, bukan teks: yang
boleh ubah/hapus ditentukan dari penulisnya, dan username yang berganti
tidak boleh memindahkan pesan lama ke orang lain.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `created_at` | - | - |
| `edited_at` | - | - |
| `message` | - | - |
| `project` | - | - |

### `class marketing.models.PurchasingPlan`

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

### `class marketing.models.RelatedDocument`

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
| `flow_step` | - | - |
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

### `class marketing.models.ShipType`

```python
class ShipType
```

**Bases:** `NamedLookup`

What a project builds, e.g. "Floating Dock".

### `class marketing.models.TaskPhase`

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

### `class marketing.models.TaskRegister`

```python
class TaskRegister
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_mulai` | - | - |
| `actual_selesai` | - | - |
| `durasi` | - | - |
| `flow_step` | - | - |
| `is_milestone` | - | - |
| `kuantitas` | - | - |
| `mulai` | - | - |
| `phase` | - | - |
| `pic` | - | - |
| `project` | - | - |
| `selesai` | - | - |
| `status` | - | Dibaca dari tanggal aktual, jadi tidak ada kolom status yang bisa lupa diubah. |
| `status_label` | - | - |
| `tahapan` | - | - |
| `task_no` | - | - |
| `terlambat` | - | - |

### `class marketing.models.Yard`

```python
class Yard
```

**Bases:** `NamedLookup`

A yard or site where a project's work happens; one project may use several.

## `marketing.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BodCommentDeleteView` | Hapus komentar, pulang ke project tempat komentarnya tampil. |
| `BodRequestCreateView` | - |
| `BodRequestDeleteView` | - |
| `BodRequestUpdateView` | - |
| `DiskusiPenulisSaja` | Ubah/hapus hanya untuk penulisnya; pesan orang lain dijawab 404. |
| `ObstacleCommentDeleteView` | - |
| `ObstacleCommentPenulisSaja` | Ubah/hapus hanya untuk penulisnya, dan pulang ke panel isunya di dashboard. |
| `ObstacleCommentUpdateView` | - |
| `ObstacleCreateView` | - |
| `ObstacleDeleteView` | - |
| `ObstacleUpdateView` | - |
| `ProjectCreateView` | - |
| `ProjectDeleteView` | - |
| `ProjectDiscussionMessageDeleteView` | - |
| `ProjectDiscussionMessageUpdateView` | - |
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
| `add_comment` | A BoD comment on exactly one parent: an issue (BoD channel of its thread) or a request. |
| `add_obstacle_comment` | - |
| `add_project_discussion_message` | - |
| `agent_source` | Tautan sumber di kartu AI Insights: tab, halaman, dan baris yang tepat, |
| `ai_analysis_api` | API endpoint to run AI analysis for a specific project. |
| `dashboard` | - |
| `delete_mom_api` | - |
| `discussion_context` | 50 pesan terbaru (terbaru dulu; template membaliknya lewat `flex-col-reverse` |
| `doc_return` | - |
| `doc_return_url` | Alamat tujuan sesudah aksi dokumen: tab dashboard asal kalau dikirim, halaman dokumen kalau tidak. |
| `document_comment_delete` | - |
| `document_delete` | - |
| `document_list` | - |
| `document_update_summary` | - |
| `documents_context` | Isi daftar dokumen, dipakai halaman dokumen dan tab Documents dashboard. |
| `flow_step_docs` | Ringkasan tiap langkah flow dari task Schedule dan dokumennya, untuk tab Flow Pra-Kontrak. |
| `issue_tracker` | - |
| `mom_detail_api` | - |
| `project_mom` | - |
| `resolve_bod_request` | - |
| `resolve_obstacle` | - |
| `save_mom_api` | - |
| `task_mark_done` | Tandai task selesai hari ini tanpa membuka form; aktual mulai ikut terisi kalau kosong. |
| `task_seed` | Isi proyek yang belum punya task dengan task contoh, supaya bentuk flow bisa dinilai. |
| `url_diskusi` | - |
| `url_panel_isu` | Panel Detail & Diskusi isu di dashboard; panelnya terbuka lewat `:target`. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DASHBOARD_TABS` | - | - |
| `DISCUSSION_LIMIT` | - | - |
| `DOC_RETURN_TABS` | - | - |
| `logger` | - | - |

### `class marketing.views.BodCommentDeleteView`

```python
class BodCommentDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

Hapus komentar, pulang ke project tempat komentarnya tampil.

Tujuannya tidak boleh dibaca dari `Referer`. Tautan hapus di issue tracker
membuka halaman konfirmasi tersendiri, dan tombol "Ya, Hapus" di sana
mem-POST ke alamat halaman konfirmasi itu juga -- jadi `Referer` menunjuk
halaman yang, begitu komentarnya terhapus, membalas 404. Lihat
md_files/design/13-tujuan-sesudah-simpan.md §3.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class marketing.views.BodRequestCreateView`

```python
class BodRequestCreateView
```

**Bases:** `PulangKeProjectTerkait`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `tab_tujuan` | - | - |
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

### `class marketing.views.BodRequestDeleteView`

```python
class BodRequestDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class marketing.views.BodRequestUpdateView`

```python
class BodRequestUpdateView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class marketing.views.DiskusiPenulisSaja`

```python
class DiskusiPenulisSaja
```

**Bases:** `AuthorOnly`, `PulangKeProjectTerkait`

Ubah/hapus hanya untuk penulisnya; pesan orang lain dijawab 404.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `url_project` | - |

##### `url_project`

```python
def url_project(project_id)
```

### `class marketing.views.ObstacleCommentDeleteView`

```python
class ObstacleCommentDeleteView
```

**Bases:** `ObstacleCommentPenulisSaja`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

### `class marketing.views.ObstacleCommentPenulisSaja`

```python
class ObstacleCommentPenulisSaja
```

**Bases:** `AuthorOnly`, `PulangKeProjectTerkait`

Ubah/hapus hanya untuk penulisnya, dan pulang ke panel isunya di dashboard.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_success_url` | - |

##### `get_success_url`

```python
def get_success_url()
```

### `class marketing.views.ObstacleCommentUpdateView`

```python
class ObstacleCommentUpdateView
```

**Bases:** `ObstacleCommentPenulisSaja`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class marketing.views.ObstacleCreateView`

```python
class ObstacleCreateView
```

**Bases:** `PulangKeProjectTerkait`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class marketing.views.ObstacleDeleteView`

```python
class ObstacleDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class marketing.views.ObstacleUpdateView`

```python
class ObstacleUpdateView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class marketing.views.ProjectCreateView`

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

### `class marketing.views.ProjectDeleteView`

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

### `class marketing.views.ProjectDiscussionMessageDeleteView`

```python
class ProjectDiscussionMessageDeleteView
```

**Bases:** `DiskusiPenulisSaja`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

### `class marketing.views.ProjectDiscussionMessageUpdateView`

```python
class ProjectDiscussionMessageUpdateView
```

**Bases:** `DiskusiPenulisSaja`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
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

### `class marketing.views.ProjectUpdateView`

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

### `class marketing.views.PulangKeProjectIni`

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

### `class marketing.views.PulangKeProjectTerkait`

```python
class PulangKeProjectTerkait
```

`success_url` yang menyebut project dari objek yang barusan disimpan.

Route `marketing:dashboard` tidak menyebut project, dan `dashboard()` di atas
mengisi yang tidak disebut itu sendiri lewat `Project.objects.first()` --
baris pertama menurut urutan default database, yang tidak ada hubungannya
dengan apa yang barusan disimpan. Sebagai pintu masuk modul jawaban itu
masuk akal; sebagai tujuan sesudah simpan tidak, karena di situ project-nya
justru sudah diketahui. Aturan lengkapnya di
md_files/design/13-tujuan-sesudah-simpan.md; bentuk yang sama di modul
localization duduk perkaranya di heruwibo/pal-monitor#61.

Project tujuannya dibaca dari `self.object`, bukan dari `?project_id=`
kiriman pemanggil: tidak semua tautan mengirimnya, dan yang mengirimnya bisa
menunjuk project lain daripada yang akhirnya dipilih di dalam form.

`DeleteView` ikut memakainya: `get_success_url()` dipanggil **sebelum**
`self.object.delete()`, dan yang dibaca `project_id` -- kolom yang sudah ada
di objeknya, jadi tidak ada query yang berangkat ke baris yang sebentar lagi
hilang.

Seluruh FK `project` di modul ini `null=True`. Objek tanpa project tetap
butuh tujuan, dan di situ `marketing:dashboard` justru jawaban yang benar --
memang tidak ada project yang bisa disebut.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `tab_tujuan` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |
| `project_id_tujuan` | - |
| `tab_tujuan_aktif` | - |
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

##### `tab_tujuan_aktif`

```python
def tab_tujuan_aktif()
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

### `class marketing.views.PurchasingPlanCreateView`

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

### `class marketing.views.PurchasingPlanDeleteView`

```python
class PurchasingPlanDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

### `class marketing.views.PurchasingPlanUpdateView`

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

### `class marketing.views.TaskRegisterCreateView`

```python
class TaskRegisterCreateView
```

**Bases:** `PulangKeProjectTerkait`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_initial` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_initial`

```python
def get_initial()
```

### `class marketing.views.TaskRegisterDeleteView`

```python
class TaskRegisterDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class marketing.views.TaskRegisterUpdateView`

```python
class TaskRegisterUpdateView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `marketing.views.add_comment`

```python
def marketing.views.add_comment(request)
```

A BoD comment on exactly one parent: an issue (BoD channel of its thread) or a request.

A post naming both or neither is refused (400).

### `marketing.views.add_obstacle_comment`

```python
def marketing.views.add_obstacle_comment(request)
```

### `marketing.views.add_project_discussion_message`

```python
def marketing.views.add_project_discussion_message(request, project_id)
```

### `marketing.views.agent_source`

```python
def marketing.views.agent_source(request, project_id, kind, row_id)
```

Tautan sumber di kartu AI Insights: tab, halaman, dan baris yang tepat,
dihitung saat diklik (lihat `insights.source_location`).

### `marketing.views.ai_analysis_api`

```python
def marketing.views.ai_analysis_api(request, project_id)
```

API endpoint to run AI analysis for a specific project.

POST because each call saves a new `ProjectAiReport`, whose signal sends it to Telegram.

### `marketing.views.dashboard`

```python
def marketing.views.dashboard(request, project_id=None)
```

### `marketing.views.delete_mom_api`

```python
def marketing.views.delete_mom_api(request, mom_id)
```

### `marketing.views.discussion_context`

```python
def marketing.views.discussion_context(project)
```

50 pesan terbaru (terbaru dulu; template membaliknya lewat `flex-col-reverse`
supaya area gulir terbuka di pesan terbaru), plus jumlah yang tidak ikut.

Kartunya sedang tidak dipasang di dashboard (keputusan user 23 Sep 2026);
model, URL, dan view dibiarkan supaya memasangnya lagi cukup di template.

ponytail: tanpa polling seperti pinishi; pesan baru terlihat saat halaman
dimuat ulang. Tambahkan polling kalau tim perlu chat real-time.

### `marketing.views.doc_return`

```python
def marketing.views.doc_return(request, project_id)
```

### `marketing.views.doc_return_url`

```python
def marketing.views.doc_return_url(request, project_id)
```

Alamat tujuan sesudah aksi dokumen: tab dashboard asal kalau dikirim, halaman dokumen kalau tidak.

Nilai `back_to_tab` dicocokkan ke daftar tetap, dan alamatnya dirakit dari URLConf,
jadi kiriman klien tidak bisa membelokkannya ke host lain.

### `marketing.views.document_comment_delete`

```python
def marketing.views.document_comment_delete(request, pk)
```

### `marketing.views.document_delete`

```python
def marketing.views.document_delete(request, pk)
```

### `marketing.views.document_list`

```python
def marketing.views.document_list(request, project_id=None)
```

### `marketing.views.document_update_summary`

```python
def marketing.views.document_update_summary(request, pk)
```

### `marketing.views.documents_context`

```python
def marketing.views.documents_context(request, project, back_to_tab='')
```

Isi daftar dokumen, dipakai halaman dokumen dan tab Documents dashboard.

`back_to_tab` terisi kalau dirender di dashboard: form dan tautan aksinya membawa
nilai itu supaya pengguna pulang ke tab yang sama, bukan ke halaman dokumen.

### `marketing.views.flow_step_docs`

```python
def marketing.views.flow_step_docs(project)
```

Ringkasan tiap langkah flow dari task Schedule dan dokumennya, untuk tab Flow Pra-Kontrak.

Tab Flow hanya membaca; task diisi di Schedule. Status langkah: Selesai kalau semua
task-nya selesai, Berjalan kalau ada yang sudah dimulai, Belum selain itu. Langkah
sekarang adalah langkah pertama yang belum Selesai, hanya kalau ada task bertahap.

### `marketing.views.issue_tracker`

```python
def marketing.views.issue_tracker(request, project_id=None)
```

### `marketing.views.mom_detail_api`

```python
def marketing.views.mom_detail_api(request, mom_id)
```

### `marketing.views.project_mom`

```python
def marketing.views.project_mom(request, project_id)
```

### `marketing.views.resolve_bod_request`

```python
def marketing.views.resolve_bod_request(request, pk)
```

### `marketing.views.resolve_obstacle`

```python
def marketing.views.resolve_obstacle(request, pk)
```

### `marketing.views.save_mom_api`

```python
def marketing.views.save_mom_api(request, project_id)
```

### `marketing.views.task_mark_done`

```python
def marketing.views.task_mark_done(request, pk)
```

Tandai task selesai hari ini tanpa membuka form; aktual mulai ikut terisi kalau kosong.

### `marketing.views.task_seed`

```python
def marketing.views.task_seed(request, project_id)
```

Isi proyek yang belum punya task dengan task contoh, supaya bentuk flow bisa dinilai.

### `marketing.views.url_diskusi`

```python
def marketing.views.url_diskusi(project_id)
```

### `marketing.views.url_panel_isu`

```python
def marketing.views.url_panel_isu(obstacle)
```

Panel Detail & Diskusi isu di dashboard; panelnya terbuka lewat `:target`.

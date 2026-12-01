# agile

## `agile.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Board` | - |
| `BoardMember` | A person a board offers when a card is given a reporter or an assignee. |
| `Bug` | Defects linked to Stories or discovered during testing. |
| `CardAttachment` | A file on a card: a screenshot, a document, a log. |
| `CardEvent` | One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at |
| `CardEvidence` | A post of proof of work on a card, with the files it carries; a reply points at the post it answers. |
| `Column` | - |
| `Epic` | - |
| `ExternalRef` | One GitLab issue or merge request tied to a card. |
| `Issue` | - |
| `Label` | - |
| `Notification` | Satu kabar Agile untuk satu user, dibaca lewat lonceng di kepala halaman. |
| `Project` | - |
| `ReportSummary` | The AI summary of one person's work over a period. |
| `RepositoryLink` | A code repository whose issues and merge requests feed one board. |
| `Sprint` | - |
| `Task` | Sub-tasks assigned to developers within a User Story. |
| `TaskAttachment` | Bukti pengerjaan sebuah Task: dokumen, gambar, slide, atau halaman HTML. |
| `TimeStampedModel` | Abstract base model for tracking creation and modification dates. |
| `UserStory` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `User` | - | - |

### `class agile.kanban.models.Board`

```python
class Board
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `issue_counter` | - | - |
| `key` | - | - |
| `name` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `add_default_columns` | - |
| `column_to_hand_over` | A column of this board that stays, for the cards of the columns in `going` (their pks). |
| `ensure_columns` | The columns of the board, giving a board that has none the five a new board starts with. |
| `first_column` | - |
| `next_number` | The next card number of this board; the board row is locked so two cards never share one. |
| `people` | Users offered for `role`: the ones picked on this board, or every active user while none is picked. |
| `prefix_for` | The prefix a project name suggests: the initials of its words, or the first three letters of one word. |

##### `add_default_columns`

```python
def add_default_columns()
```

##### `column_to_hand_over`

```python
def column_to_hand_over(going)
```

A column of this board that stays, for the cards of the columns in `going` (their pks).

##### `ensure_columns`

```python
def ensure_columns()
```

The columns of the board, giving a board that has none the five a new board starts with.

##### `first_column`

```python
def first_column()
```

##### `next_number`

```python
def next_number()
```

The next card number of this board; the board row is locked so two cards never share one.

##### `people`

```python
def people(role)
```

Users offered for `role`: the ones picked on this board, or every active user while none is picked.

##### `prefix_for`

```python
def prefix_for(name, exclude_pk=None, fallback='')
```

The prefix a project name suggests: the initials of its words, or the first three letters of one word.

A prefix another project holds gets a number after it. A name with fewer than two letters makes `fallback`, which
is '' unless the caller needs a prefix anyway.

ponytail: two projects made at the same moment can pick the same prefix, and one of them gets an error page. A
retry on the unique constraint would remove it.

### `class agile.kanban.models.BoardMember`

```python
class BoardMember
```

**Bases:** `models.Model`

A person a board offers when a card is given a reporter or an assignee.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `board` | - | - |
| `role` | - | - |
| `user` | - | - |

### `class agile.models.Bug`

```python
class Bug
```

**Bases:** `TimeStampedModel`

Defects linked to Stories or discovered during testing.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `assigned_to` | - | - |
| `is_resolved` | - | - |
| `project` | - | - |
| `reported_by` | - | - |
| `reproduction_steps` | - | - |
| `severity` | - | - |
| `title` | - | - |
| `user_story` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | A bug filed against a story belongs to that story's project. |

##### `clean`

```python
def clean()
```

A bug filed against a story belongs to that story's project.

`project` stays a column because a bug may have no story.

### `class agile.kanban.models.CardAttachment`

```python
class CardAttachment
```

**Bases:** `models.Model`

A file on a card: a screenshot, a document, a log.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `evidence` | - | - |
| `file` | - | - |
| `filename` | - | - |
| `issue` | - | - |
| `kind` | - | How the card shows it right away: an image, a web page (in an isolated frame) or a link. |
| `uploaded_by` | - | - |

### `class agile.kanban.models.CardEvent`

```python
class CardEvent
```

**Bases:** `models.Model`

One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at
that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of
them filters on `kind=MOVED`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actor` | - | - |
| `at` | - | - |
| `issue` | - | - |
| `kind` | - | - |
| `note` | - | - |
| `owner` | - | - |
| `to_category` | - | - |
| `to_column_name` | - | - |

### `class agile.kanban.models.CardEvidence`

```python
class CardEvidence
```

**Bases:** `models.Model`

A post of proof of work on a card, with the files it carries; a reply points at the post it answers.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `body` | - | - |
| `created_at` | - | - |
| `issue` | - | - |
| `mentor` | - | - |
| `reply_to` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `waiting_for_help` | The posts that ask a mentor for help and have no answer yet: the one rule, for the board mark and the panel. |

##### `waiting_for_help`

```python
def waiting_for_help()
```

The posts that ask a mentor for help and have no answer yet: the one rule, for the board mark and the panel.

### `class agile.kanban.models.Column`

```python
class Column
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `board` | - | - |
| `category` | - | - |
| `name` | - | - |
| `position` | - | - |
| `wip_limit` | - | - |

### `class agile.models.Epic`

```python
class Epic
```

**Bases:** `TimeStampedModel`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `color_code` | - | - |
| `project` | - | - |
| `summary` | - | - |
| `title` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | An epic moves to another project only once no story of the old one is filed under it. |

##### `clean`

```python
def clean()
```

An epic moves to another project only once no story of the old one is filed under it.

### `class agile.kanban.models.ExternalRef`

```python
class ExternalRef
```

**Bases:** `models.Model`

One GitLab issue or merge request tied to a card.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `iid` | - | - |
| `issue` | - | - |
| `kind` | - | - |
| `labels` | - | - |
| `repository` | - | - |
| `state` | - | - |
| `sync_error` | - | - |
| `synced_at` | - | - |
| `title` | - | - |
| `web_url` | - | - |

### `class agile.kanban.models.Issue`

```python
class Issue(*args, **kwargs)
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `assignee` | - | - |
| `board` | - | - |
| `column` | - | - |
| `created_at` | - | - |
| `description` | - | - |
| `due_date` | - | - |
| `due_note` | - | - |
| `is_done` | - | - |
| `issue_type` | - | - |
| `key` | - | - |
| `labels` | - | - |
| `number` | - | - |
| `priority` | - | - |
| `rank` | - | - |
| `reporter` | - | - |
| `title` | - | - |
| `updated_at` | - | - |
| `urgency` | - | How close the target date is: done, overdue, today, soon (up to 3 days), week, later or none. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `save` | - |

##### `clean`

```python
def clean()
```

##### `save`

```python
def save(*args, **kwargs)
```

### `class agile.kanban.models.Label`

```python
class Label
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `color` | - | - |
| `name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `named` | The label called `name` in any letter case, made when there is none. |

##### `named`

```python
def named(name)
```

The label called `name` in any letter case, made when there is none.

### `class agile.models.Notification`

```python
class Notification
```

**Bases:** `models.Model`

Satu kabar Agile untuk satu user, dibaca lewat lonceng di kepala halaman.

Bentuknya mengikuti `sourcing_registry.Notification` (path tujuan, bukan
nama rute), tapi tabelnya sendiri: yang itu kotak masuk vendor.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `body` | - | - |
| `created_at` | - | - |
| `event` | - | - |
| `is_read` | - | - |
| `recipient` | - | - |
| `target_url` | - | - |

### `class agile.models.Project`

```python
class Project
```

**Bases:** `TimeStampedModel`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `description` | - | - |
| `key` | - | - |
| `members` | - | - |
| `name` | - | - |
| `product_owner` | - | - |
| `scrum_master` | - | - |

### `class agile.taskreport.models.ReportSummary`

```python
class ReportSummary
```

**Bases:** `AiReportBase`

The AI summary of one person's work over a period.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `period_end` | - | - |
| `period_start` | - | - |
| `person` | - | - |

### `class agile.kanban.models.RepositoryLink`

```python
class RepositoryLink
```

**Bases:** `models.Model`

A code repository whose issues and merge requests feed one board.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `board` | - | - |
| `host` | - | - |
| `path` | - | - |

### `class agile.models.Sprint`

```python
class Sprint
```

**Bases:** `TimeStampedModel`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `capacity_story_points` | - | - |
| `end_date` | - | - |
| `goal` | - | - |
| `name` | - | - |
| `project` | - | - |
| `start_date` | - | - |
| `status` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | A sprint moves to another project only once no story of the old one is in it. |

##### `clean`

```python
def clean()
```

A sprint moves to another project only once no story of the old one is in it.

### `class agile.models.Task`

```python
class Task
```

**Bases:** `TimeStampedModel`

Sub-tasks assigned to developers within a User Story.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `assigned_to` | - | - |
| `estimated_hours` | - | - |
| `is_completed` | - | - |
| `task_type` | - | - |
| `title` | - | - |
| `user_story` | - | - |

### `class agile.models.TaskAttachment`

```python
class TaskAttachment
```

**Bases:** `models.Model`

Bukti pengerjaan sebuah Task: dokumen, gambar, slide, atau halaman HTML.

Bukan `TimeStampedModel`: lampiran tidak ikut berkas Excel papan SDLC, jadi
ia tidak butuh penanda baris import.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `file` | - | - |
| `filename` | - | - |
| `task` | - | - |
| `uploaded_by` | - | - |

### `class agile.models.TimeStampedModel`

```python
class TimeStampedModel
```

**Bases:** `ImportableModel`

Abstract base model for tracking creation and modification dates.

Turun dari `ImportableModel`, jadi keenam model papan SDLC ikut membawa
penanda barisnya di berkas Excel -- lihat `agile/import_models.py`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `updated_at` | - | - |

### `class agile.models.UserStory`

```python
class UserStory
```

**Bases:** `TimeStampedModel`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `acceptance_criteria` | - | - |
| `assignee` | - | - |
| `description` | - | - |
| `epic` | - | - |
| `priority` | - | - |
| `project` | - | - |
| `sprint` | - | - |
| `status` | - | - |
| `story_points` | - | - |
| `title` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | The epic and sprint of a story belong to the story's own project. |

##### `clean`

```python
def clean()
```

The epic and sprint of a story belong to the story's own project.

`project` stays a column because a story may have neither. Django has no
composite FK, so the rule lives here, and the forms only offer rows of
the chosen project. A story with bugs filed under its project does not
move away from them.

## `agile.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BaseAgileCreateView` | - |
| `BaseAgileDeleteView` | - |
| `BaseAgileUpdateView` | - |
| `BugCreateView` | - |
| `BugDeleteView` | - |
| `BugUpdateView` | - |
| `EpicCreateView` | - |
| `EpicDeleteView` | - |
| `EpicUpdateView` | - |
| `GenericList` | Deklarasi satu daftar generik modul agile. |
| `ProjectCreateView` | - |
| `ProjectDeleteView` | - |
| `ProjectUpdateView` | - |
| `SprintCreateView` | - |
| `SprintDeleteView` | - |
| `SprintUpdateView` | - |
| `TaskCreateView` | - |
| `TaskDeleteView` | - |
| `TaskEvidenceMixin` | Simpan berkas bukti dari field `evidence` form Task, dan tampilkan yang sudah ada. |
| `TaskUpdateView` | - |
| `UserStoryDeleteView` | - |
| `UserStoryUpdateView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `agile_dashboard` | Papan kanban sprint yang sedang berjalan, atau sprint terakhir. |
| `agile_gantt_chart` | Jadwal sprint modul agile, plus story yang belum dijadwalkan. |
| `notification_open` | Tandai satu kabar sudah dibaca, lalu buka halaman yang dituju. |
| `notification_read_all` | Tandai semua kabar user ini sudah dibaca, lalu kembali ke halaman asalnya. |
| `project_excel` | Berkas papan SDLC berisi project yang sedang tersaring di layar. |
| `project_list` | Daftar project, sekaligus pintu masuk modul agile, dengan infografisnya. |
| `project_rows` | Tabel daftar project saja, diambil halamannya lewat htmx. |
| `project_table_spec` | Deklarasi tabel daftar project. |
| `sprint_kanban_board` | Papan kanban satu sprint yang disebut alamatnya. |
| `story_create` | Creates a new User Story via HTMX/Alpine modal. |
| `story_list` | Daftar story, dengan modal pembuatan story. |
| `story_rows` | Tabel daftar story saja, diambil halamannya lewat htmx. |
| `story_table_spec` | Deklarasi tabel daftar story, dengan bentuk yang sama seperti daftar lain. |
| `task_attachment_delete` | Buang satu berkas bukti dari sebuah Task, lalu kembali ke form Task-nya. |
| `update_story_status` | HTMX Endpoint: Triggered when a card is dropped in a new column. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BUG_LIST` | - | - |
| `EPIC_LIST` | - | - |
| `GENERIC_LISTS` | - | - |
| `LATEST_TASKS` | - | - |
| `PROJECT_PAGE_SIZE` | - | - |
| `SLUG` | - | - |
| `SPRINT_LIST` | - | - |
| `TASK_LIST` | - | - |

### `class agile.views.BaseAgileCreateView`

```python
class BaseAgileCreateView
```

**Bases:** `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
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

### `class agile.views.BaseAgileDeleteView`

```python
class BaseAgileDeleteView
```

**Bases:** `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `class agile.views.BaseAgileUpdateView`

```python
class BaseAgileUpdateView
```

**Bases:** `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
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

### `class agile.views.BugCreateView`

```python
class BugCreateView
```

**Bases:** `BaseAgileCreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.BugDeleteView`

```python
class BugDeleteView
```

**Bases:** `BaseAgileDeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

### `class agile.views.BugUpdateView`

```python
class BugUpdateView
```

**Bases:** `BaseAgileUpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.EpicCreateView`

```python
class EpicCreateView
```

**Bases:** `BaseAgileCreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.EpicDeleteView`

```python
class EpicDeleteView
```

**Bases:** `BaseAgileDeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

### `class agile.views.EpicUpdateView`

```python
class EpicUpdateView
```

**Bases:** `BaseAgileUpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.GenericList`

```python
class GenericList(model: type, noun: str, title: str, desc: str, empty_hint: str, identifier_lookup: tuple[str, ...], related: tuple[str, ...] = (), prefetch: tuple[str, ...] = (), extra: tuple[Column, ...] = (), filter_threshold: int | None = 0)
```

Deklarasi satu daftar generik modul agile.

`identifier_lookup` menyebut jalan ORM yang disaring kotak search kolom
penanda baris. Kolom itu mencetak `str()` barisnya, yang tidak menunjuk
field mana pun, jadi tanpa lookup ia tidak akan pernah dapat filter dan yang
terbaca di layar justru satu-satunya yang tidak bisa dicari.

`extra` adalah kolom milik model ini sendiri, diambil dari field form
create-nya, dan berdiri di antara penanda baris dan Created at. Sel-selnya
digambar `_generic_cell.html` menurut `key`-nya, jadi kolom baru butuh satu
cabang di sana.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `desc` | `str` | - |
| `empty_hint` | `str` | - |
| `extra` | `tuple[Column, ...]` | - |
| `filter_threshold` | `int \| None` | - |
| `identifier_lookup` | `tuple[str, ...]` | - |
| `model` | `type` | - |
| `noun` | `str` | - |
| `prefetch` | `tuple[str, ...]` | - |
| `related` | `tuple[str, ...]` | - |
| `slug` | `str` | - |
| `title` | `str` | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `columns` | Kolom tabelnya untuk permintaan ini. |
| `queryset` | Isi tabelnya, sebelum satu filter pun dipakai. |
| `route` | Nama rute modul ini untuk sebuah aksi (`agile:sprint_update`). |
| `spec` | - |

##### `columns`

```python
def columns(*, may_write)
```

Kolom tabelnya untuk permintaan ini.

Kolom `extra` milik tiap model, dan kolom aksi cuma digambar untuk yang
boleh mengubah data; keduanya dibaca juga oleh partial barisnya.
Kepala kolom, `colspan` keadaan kosong, dan panel filternya semuanya
dibaca dari daftar ini, jadi kolom yang gugur gugur di ketiganya
sekaligus -- termasuk `colspan`, yang tanpa lapisan ini adalah angka
mati yang diam saja saat salah.

##### `queryset`

```python
def queryset()
```

Isi tabelnya, sebelum satu filter pun dipakai.

Yang terbaru di atas: daftar ini dibuka untuk melihat apa yang baru
masuk, bukan untuk membaca arsipnya dari awal. `-id` menyusul sebagai
pemutus karena baris yang lahir dari satu berkas import bisa punya
`created_at` yang sama persis, dan urutan yang tidak pasti membuat satu
baris muncul di dua halaman sekaligus sementara baris lain tidak muncul
di mana pun.

##### `route`

```python
def route(action: str) -> str
```

Nama rute modul ini untuk sebuah aksi (`agile:sprint_update`).

##### `spec`

```python
def spec(*, may_write)
```

### `class agile.views.ProjectCreateView`

```python
class ProjectCreateView
```

**Bases:** `BaseAgileCreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.ProjectDeleteView`

```python
class ProjectDeleteView
```

**Bases:** `BaseAgileDeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

### `class agile.views.ProjectUpdateView`

```python
class ProjectUpdateView
```

**Bases:** `BaseAgileUpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.SprintCreateView`

```python
class SprintCreateView
```

**Bases:** `BaseAgileCreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.SprintDeleteView`

```python
class SprintDeleteView
```

**Bases:** `BaseAgileDeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

### `class agile.views.SprintUpdateView`

```python
class SprintUpdateView
```

**Bases:** `BaseAgileUpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.TaskCreateView`

```python
class TaskCreateView
```

**Bases:** `TaskEvidenceMixin`, `BaseAgileCreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.TaskDeleteView`

```python
class TaskDeleteView
```

**Bases:** `BaseAgileDeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

### `class agile.views.TaskEvidenceMixin`

```python
class TaskEvidenceMixin
```

Simpan berkas bukti dari field `evidence` form Task, dan tampilkan yang sudah ada.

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

### `class agile.views.TaskUpdateView`

```python
class TaskUpdateView
```

**Bases:** `TaskEvidenceMixin`, `BaseAgileUpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

### `class agile.views.UserStoryDeleteView`

```python
class UserStoryDeleteView
```

**Bases:** `BaseAgileDeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `class agile.views.UserStoryUpdateView`

```python
class UserStoryUpdateView
```

**Bases:** `BaseAgileUpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `agile.views.agile_dashboard`

```python
def agile.views.agile_dashboard(request)
```

Papan kanban sprint yang sedang berjalan, atau sprint terakhir.

### `agile.views.agile_gantt_chart`

```python
def agile.views.agile_gantt_chart(request)
```

Jadwal sprint modul agile, plus story yang belum dijadwalkan.

### `agile.views.notification_open`

```python
def agile.views.notification_open(request, pk)
```

Tandai satu kabar sudah dibaca, lalu buka halaman yang dituju.

GET karena ini tautan di daftar lonceng. Yang ditulisnya cuma tanda baca
milik user itu sendiri, dan membukanya dua kali hasilnya sama.

### `agile.views.notification_read_all`

```python
def agile.views.notification_read_all(request)
```

Tandai semua kabar user ini sudah dibaca, lalu kembali ke halaman asalnya.

### `agile.views.project_excel`

```python
def agile.views.project_excel(request)
```

Berkas papan SDLC berisi project yang sedang tersaring di layar.

**POST, bukan GET, dan itu bukan kerapian.** Export tidak cuma membaca: ia
menanam penanda pada tiap baris yang ikut di dalamnya, dan penanda itu yang
membuat berkasnya bisa dimasukkan kembali tanpa menggandakan isinya. Sebuah
GET yang menulis lolos begitu saja dari `AppAccessMiddleware`, yang menyaring
akses tulis per method dan membiarkan method aman lewat -- jadi pengguna
yang cuma boleh membaca akan bisa menulis penanda lewat tautan biasa. Ia juga
dijalankan oleh apa pun yang memuat tautan di muka.

Karena method-nya tidak aman, penjagaannya sudah selesai di middleware itu
dan tidak diulang di sini; alasan kenapa penyaringannya tinggal di satu
tempat ada di `custom_auth/middleware.py`.

Lingkupnya seluruh baris yang lolos filter, bukan halaman yang sedang
terbuka: yang diminta orang saat menekan tombolnya adalah daftar yang barusan
ia susun, bukan sepuluh baris pertamanya. Filternya sendiri dibaca dari query
string yang dibawa `action` form-nya, jadi berkas yang turun dan tabel yang
terbaca di layar tidak bisa berisi project yang berbeda.

Daftar pk-nya disebut apa adanya, bukan `None`. Filter yang tidak menyisakan
satu project pun harus menghasilkan berkas kosong, bukan berkas berisi
seluruh papan.

### `agile.views.project_list`

```python
def agile.views.project_list(request)
```

Daftar project, sekaligus pintu masuk modul agile, dengan infografisnya.

### `agile.views.project_rows`

```python
def agile.views.project_rows(request)
```

Tabel daftar project saja, diambil halamannya lewat htmx.

Dipanggil saat sebuah nomor halaman diklik. Yang dikirim balik cuma region
tabelnya -- kepala kolom, baris, dan kaki bernomor -- bukan halaman penuh,
jadi panel filter dan angka ringkasan di kepala tabel tidak ikut tertukar di
browser.

### `agile.views.project_table_spec`

```python
def agile.views.project_table_spec()
```

Deklarasi tabel daftar project.

Satu deklarasi dibaca tiga tempat sekaligus -- kepala kolom, panel filter,
dan kaki bernomor halaman -- jadi ketiganya tidak bisa berbeda pendapat soal
kolom mana yang ada dan bagaimana ia disaring.

Tidak satu kolom pun menyebut filternya sendiri, dan itu memang cukup:
`key` dan `name` jadi kotak search, kedua kolom orang jadi chip berisi nama
yang benar-benar dipakai baris data, dan tiga kolom sisanya tidak menunjuk
field mana pun sehingga tidak dapat filter tanpa perlu menolak apa-apa --
dua kolom hitungan yang lahir dari annotate, dan kolom aksi. Tebakannya
dijelaskan di md_files/design/06 §3.

### `agile.views.sprint_kanban_board`

```python
def agile.views.sprint_kanban_board(request, sprint_id)
```

Papan kanban satu sprint yang disebut alamatnya.

### `agile.views.story_create`

```python
def agile.views.story_create(request)
```

Creates a new User Story via HTMX/Alpine modal.

### `agile.views.story_list`

```python
def agile.views.story_list(request)
```

Daftar story, dengan modal pembuatan story.

### `agile.views.story_rows`

```python
def agile.views.story_rows(request)
```

Tabel daftar story saja, diambil halamannya lewat htmx.

### `agile.views.story_table_spec`

```python
def agile.views.story_table_spec(*, may_write)
```

Deklarasi tabel daftar story, dengan bentuk yang sama seperti daftar lain.

Kolom Title menyaring judul dan deskripsinya sekaligus, karena keduanya
tercetak di sel yang sama. Kolom aksi cuma ada untuk yang boleh menulis.

### `agile.views.task_attachment_delete`

```python
def agile.views.task_attachment_delete(request, pk)
```

Buang satu berkas bukti dari sebuah Task, lalu kembali ke form Task-nya.

### `agile.views.update_story_status`

```python
def agile.views.update_story_status(request, story_id)
```

HTMX Endpoint: Triggered when a card is dropped in a new column.
Updates the story's status and returns an updated card fragment.

## `agile.kanban.models`

The Kanban sub of the agile module: boards, columns and cards, with no link to the Scrum tables.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Board` | - |
| `BoardMember` | A person a board offers when a card is given a reporter or an assignee. |
| `CardAttachment` | A file on a card: a screenshot, a document, a log. |
| `CardEvent` | One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at |
| `CardEvidence` | A post of proof of work on a card, with the files it carries; a reply points at the post it answers. |
| `Column` | - |
| `ExternalRef` | One GitLab issue or merge request tied to a card. |
| `Issue` | - |
| `Label` | - |
| `RepositoryLink` | A code repository whose issues and merge requests feed one board. |

| Function | Ringkasan |
| :--- | :--- |
| `move_cards_to_another_column` | A deleted column hands its cards to another column of their board; cards of a deleted board go with it. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DEFAULT_COLUMNS` | - | - |
| `User` | - | - |

### `class agile.kanban.models.Board`

```python
class Board
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `issue_counter` | - | - |
| `key` | - | - |
| `name` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `add_default_columns` | - |
| `column_to_hand_over` | A column of this board that stays, for the cards of the columns in `going` (their pks). |
| `ensure_columns` | The columns of the board, giving a board that has none the five a new board starts with. |
| `first_column` | - |
| `next_number` | The next card number of this board; the board row is locked so two cards never share one. |
| `people` | Users offered for `role`: the ones picked on this board, or every active user while none is picked. |
| `prefix_for` | The prefix a project name suggests: the initials of its words, or the first three letters of one word. |

##### `add_default_columns`

```python
def add_default_columns()
```

##### `column_to_hand_over`

```python
def column_to_hand_over(going)
```

A column of this board that stays, for the cards of the columns in `going` (their pks).

##### `ensure_columns`

```python
def ensure_columns()
```

The columns of the board, giving a board that has none the five a new board starts with.

##### `first_column`

```python
def first_column()
```

##### `next_number`

```python
def next_number()
```

The next card number of this board; the board row is locked so two cards never share one.

##### `people`

```python
def people(role)
```

Users offered for `role`: the ones picked on this board, or every active user while none is picked.

##### `prefix_for`

```python
def prefix_for(name, exclude_pk=None, fallback='')
```

The prefix a project name suggests: the initials of its words, or the first three letters of one word.

A prefix another project holds gets a number after it. A name with fewer than two letters makes `fallback`, which
is '' unless the caller needs a prefix anyway.

ponytail: two projects made at the same moment can pick the same prefix, and one of them gets an error page. A
retry on the unique constraint would remove it.

### `class agile.kanban.models.BoardMember`

```python
class BoardMember
```

**Bases:** `models.Model`

A person a board offers when a card is given a reporter or an assignee.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `board` | - | - |
| `role` | - | - |
| `user` | - | - |

### `class agile.kanban.models.CardAttachment`

```python
class CardAttachment
```

**Bases:** `models.Model`

A file on a card: a screenshot, a document, a log.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `evidence` | - | - |
| `file` | - | - |
| `filename` | - | - |
| `issue` | - | - |
| `kind` | - | How the card shows it right away: an image, a web page (in an isolated frame) or a link. |
| `uploaded_by` | - | - |

### `class agile.kanban.models.CardEvent`

```python
class CardEvent
```

**Bases:** `models.Model`

One line of the history of a card: it was created, moved, or someone wrote a note on it. `owner` is who it was assigned to at
that moment. `to_category` and `to_column_name` say where the card was; they are a destination only for a move, so a reader of
them filters on `kind=MOVED`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actor` | - | - |
| `at` | - | - |
| `issue` | - | - |
| `kind` | - | - |
| `note` | - | - |
| `owner` | - | - |
| `to_category` | - | - |
| `to_column_name` | - | - |

### `class agile.kanban.models.CardEvidence`

```python
class CardEvidence
```

**Bases:** `models.Model`

A post of proof of work on a card, with the files it carries; a reply points at the post it answers.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `body` | - | - |
| `created_at` | - | - |
| `issue` | - | - |
| `mentor` | - | - |
| `reply_to` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `waiting_for_help` | The posts that ask a mentor for help and have no answer yet: the one rule, for the board mark and the panel. |

##### `waiting_for_help`

```python
def waiting_for_help()
```

The posts that ask a mentor for help and have no answer yet: the one rule, for the board mark and the panel.

### `class agile.kanban.models.Column`

```python
class Column
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `board` | - | - |
| `category` | - | - |
| `name` | - | - |
| `position` | - | - |
| `wip_limit` | - | - |

### `class agile.kanban.models.ExternalRef`

```python
class ExternalRef
```

**Bases:** `models.Model`

One GitLab issue or merge request tied to a card.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `iid` | - | - |
| `issue` | - | - |
| `kind` | - | - |
| `labels` | - | - |
| `repository` | - | - |
| `state` | - | - |
| `sync_error` | - | - |
| `synced_at` | - | - |
| `title` | - | - |
| `web_url` | - | - |

### `class agile.kanban.models.Issue`

```python
class Issue(*args, **kwargs)
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `assignee` | - | - |
| `board` | - | - |
| `column` | - | - |
| `created_at` | - | - |
| `description` | - | - |
| `due_date` | - | - |
| `due_note` | - | - |
| `is_done` | - | - |
| `issue_type` | - | - |
| `key` | - | - |
| `labels` | - | - |
| `number` | - | - |
| `priority` | - | - |
| `rank` | - | - |
| `reporter` | - | - |
| `title` | - | - |
| `updated_at` | - | - |
| `urgency` | - | How close the target date is: done, overdue, today, soon (up to 3 days), week, later or none. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `save` | - |

##### `clean`

```python
def clean()
```

##### `save`

```python
def save(*args, **kwargs)
```

### `class agile.kanban.models.Label`

```python
class Label
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `color` | - | - |
| `name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `named` | The label called `name` in any letter case, made when there is none. |

##### `named`

```python
def named(name)
```

The label called `name` in any letter case, made when there is none.

### `class agile.kanban.models.RepositoryLink`

```python
class RepositoryLink
```

**Bases:** `models.Model`

A code repository whose issues and merge requests feed one board.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `board` | - | - |
| `host` | - | - |
| `path` | - | - |

### `agile.kanban.models.move_cards_to_another_column`

```python
def agile.kanban.models.move_cards_to_another_column(collector, field, sub_objs, using)
```

A deleted column hands its cards to another column of their board; cards of a deleted board go with it.

## `agile.kanban.views`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `current_board` | The board named by `?board=` or a posted `board`, else the last one picked, else the first; None without boards. |
| `kanban_attachment_delete` | - |
| `kanban_board` | - |
| `kanban_board_create` | - |
| `kanban_board_update` | - |
| `kanban_column_create` | - |
| `kanban_column_delete` | - |
| `kanban_column_list` | - |
| `kanban_column_update` | - |
| `kanban_issue_bulk_create` | - |
| `kanban_issue_create` | - |
| `kanban_issue_delete` | - |
| `kanban_issue_detail` | - |
| `kanban_issue_note_create` | A line in the history of the card, said by whoever writes to the board (the one who assigned the work). |
| `kanban_issue_update` | - |
| `may_act_on` | Evidence goes on a card, and the card is moved, by the person it is assigned to or by anyone who may write to the board. |
| `may_work_on` | What the page asks to draw a grip or a form: `may_act_on` and the scope. The POST routes get the scope from the middleware. |
| `remember_board` | - |
| `update_kanban_issue_column` | - |
| `with_board` | Passes the current board as the first argument; with no board yet, sends the person to make one. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DONE_VISIBLE_DAYS` | - | - |
| `NOTE_MAX` | - | - |
| `User` | - | - |

### `agile.kanban.views.current_board`

```python
def agile.kanban.views.current_board(request)
```

The board named by `?board=` or a posted `board`, else the last one picked, else the first; None without boards.

### `agile.kanban.views.kanban_attachment_delete`

```python
def agile.kanban.views.kanban_attachment_delete(request, pk)
```

### `agile.kanban.views.kanban_board`

```python
def agile.kanban.views.kanban_board(request, board)
```

### `agile.kanban.views.kanban_board_create`

```python
def agile.kanban.views.kanban_board_create(request)
```

### `agile.kanban.views.kanban_board_update`

```python
def agile.kanban.views.kanban_board_update(request, pk)
```

### `agile.kanban.views.kanban_column_create`

```python
def agile.kanban.views.kanban_column_create(request, board)
```

### `agile.kanban.views.kanban_column_delete`

```python
def agile.kanban.views.kanban_column_delete(request, pk)
```

### `agile.kanban.views.kanban_column_list`

```python
def agile.kanban.views.kanban_column_list(request, board)
```

### `agile.kanban.views.kanban_column_update`

```python
def agile.kanban.views.kanban_column_update(request, pk)
```

### `agile.kanban.views.kanban_issue_bulk_create`

```python
def agile.kanban.views.kanban_issue_bulk_create(request, board)
```

### `agile.kanban.views.kanban_issue_create`

```python
def agile.kanban.views.kanban_issue_create(request, board)
```

### `agile.kanban.views.kanban_issue_delete`

```python
def agile.kanban.views.kanban_issue_delete(request, pk)
```

### `agile.kanban.views.kanban_issue_detail`

```python
def agile.kanban.views.kanban_issue_detail(request, pk)
```

### `agile.kanban.views.kanban_issue_note_create`

```python
def agile.kanban.views.kanban_issue_note_create(request, pk)
```

A line in the history of the card, said by whoever writes to the board (the one who assigned the work).

### `agile.kanban.views.kanban_issue_update`

```python
def agile.kanban.views.kanban_issue_update(request, pk)
```

### `agile.kanban.views.may_act_on`

```python
def agile.kanban.views.may_act_on(request, card)
```

Evidence goes on a card, and the card is moved, by the person it is assigned to or by anyone who may write to the board.

### `agile.kanban.views.may_work_on`

```python
def agile.kanban.views.may_work_on(request, card)
```

What the page asks to draw a grip or a form: `may_act_on` and the scope. The POST routes get the scope from the middleware.

### `agile.kanban.views.remember_board`

```python
def agile.kanban.views.remember_board(request, board)
```

### `agile.kanban.views.update_kanban_issue_column`

```python
def agile.kanban.views.update_kanban_issue_column(request, pk)
```

### `agile.kanban.views.with_board`

```python
def agile.kanban.views.with_board(view)
```

Passes the current board as the first argument; with no board yet, sends the person to make one.

## `agile.taskreport.models`

Models of the Reporting Task sub.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ReportSummary` | The AI summary of one person's work over a period. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `User` | - | - |

### `class agile.taskreport.models.ReportSummary`

```python
class ReportSummary
```

**Bases:** `AiReportBase`

The AI summary of one person's work over a period.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `period_end` | - | - |
| `period_start` | - | - |
| `person` | - | - |

## `agile.taskreport.services`

What the Reporting Task pages and the AI agent read: one list of finished and open work from Scrum and Kanban.

Only reads Scrum and Kanban tables. The rule for "finished" and every sum lives here so a page and the agent cannot
disagree. An intern is a person a Kanban project lists as an assignee and no project lists as a reporter; everyone else
is an employee, so a project with no assignee list has none.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `WorkRecord` | - |

| Function | Ringkasan |
| :--- | :--- |
| `bug_summary` | Open bugs by level and source, by age bucket, and bugs opened against closed per week (last 8 weeks). |
| `clean_group` | - |
| `clean_source` | - |
| `evidence_posts` | Posts of evidence over the period, as bars: [{'label', 'interns', 'others'}], the others being whoever replies. |
| `finished_by_kind` | How many of each kind (story, task, bug) were finished in the period. |
| `group_figures` | Finished in the period and open now for each group, read from the work itself so that work with no person is in the |
| `help_requests` | The posts that tagged a mentor in the period: how many still wait for an answer and how many no longer do (answered, or |
| `in_group` | The records of `group`: the interns' or everyone else's (work with no person counts with the employees). |
| `intern_ids` | The people the Kanban projects list as assignees and no project lists as reporters. |
| `is_intern` | Whether `person_id` is one of `interns`; work with no person is nobody's, so it counts with the employees. |
| `kanban_records` | - |
| `open_by_age` | How many open items are in each age bucket of `BUG_AGE_BUCKETS`. |
| `person_rows` | One row per person with work finished in the period or still open, ordered by name. |
| `records` | - |
| `resolve_period` | (start, end, preset) from request params; a bad or reversed date falls back to the last two weeks. |
| `scrum_records` | - |
| `shows` | Whether the pages draw the employees (`which` EMPLOYEES) or the interns (INTERNS) when `group` is asked for. |
| `throughput` | Finished work over the period, as bars: [{'label', 'employees', 'interns', 'estimated'}]. |
| `totals` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BUG_AGE_BUCKETS` | - | - |
| `BUG_TREND_WEEKS` | - | - |
| `DAILY_BARS_UP_TO_DAYS` | - | - |
| `DEFAULT_DAYS` | - | - |
| `GROUPS` | - | - |
| `MAX_DAYS` | - | - |
| `SOURCES` | - | - |

### `class agile.taskreport.services.WorkRecord`

```python
class WorkRecord(source: str, kind: str, key: str, title: str, person: object, level: str, group: str, done: bool, opened_at: datetime, done_at: datetime | None, estimated: bool)
```

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `done` | `bool` | - |
| `done_at` | `datetime \| None` | - |
| `estimated` | `bool` | - |
| `group` | `str` | - |
| `key` | `str` | - |
| `kind` | `str` | - |
| `level` | `str` | - |
| `opened_at` | `datetime` | - |
| `person` | `object` | - |
| `source` | `str` | - |
| `title` | `str` | - |

### `agile.taskreport.services.bug_summary`

```python
def agile.taskreport.services.bug_summary(source=KANBAN, work=None)
```

Open bugs by level and source, by age bucket, and bugs opened against closed per week (last 8 weeks).

### `agile.taskreport.services.clean_group`

```python
def agile.taskreport.services.clean_group(value)
```

### `agile.taskreport.services.clean_source`

```python
def agile.taskreport.services.clean_source(value)
```

### `agile.taskreport.services.evidence_posts`

```python
def agile.taskreport.services.evidence_posts(start, end, interns=None)
```

Posts of evidence over the period, as bars: [{'label', 'interns', 'others'}], the others being whoever replies.

### `agile.taskreport.services.finished_by_kind`

```python
def agile.taskreport.services.finished_by_kind(start, end, work=None, source=KANBAN)
```

How many of each kind (story, task, bug) were finished in the period.

### `agile.taskreport.services.group_figures`

```python
def agile.taskreport.services.group_figures(start, end, work, interns)
```

Finished in the period and open now for each group, read from the work itself so that work with no person is in the
employees' figures as it is in the totals: {EMPLOYEES: {'finished', 'open'}, INTERNS: {...}}.

### `agile.taskreport.services.help_requests`

```python
def agile.taskreport.services.help_requests(start, end)
```

The posts that tagged a mentor in the period: how many still wait for an answer and how many no longer do (answered, or
the card is done).

### `agile.taskreport.services.in_group`

```python
def agile.taskreport.services.in_group(work, group, interns)
```

The records of `group`: the interns' or everyone else's (work with no person counts with the employees).

### `agile.taskreport.services.intern_ids`

```python
def agile.taskreport.services.intern_ids()
```

The people the Kanban projects list as assignees and no project lists as reporters.

### `agile.taskreport.services.is_intern`

```python
def agile.taskreport.services.is_intern(person_id, interns)
```

Whether `person_id` is one of `interns`; work with no person is nobody's, so it counts with the employees.

### `agile.taskreport.services.kanban_records`

```python
def agile.taskreport.services.kanban_records()
```

### `agile.taskreport.services.open_by_age`

```python
def agile.taskreport.services.open_by_age(work)
```

How many open items are in each age bucket of `BUG_AGE_BUCKETS`.

### `agile.taskreport.services.person_rows`

```python
def agile.taskreport.services.person_rows(start, end, source=KANBAN, work=None, interns=None)
```

One row per person with work finished in the period or still open, ordered by name.

### `agile.taskreport.services.records`

```python
def agile.taskreport.services.records(source=KANBAN)
```

### `agile.taskreport.services.resolve_period`

```python
def agile.taskreport.services.resolve_period(params, today=None)
```

(start, end, preset) from request params; a bad or reversed date falls back to the last two weeks.

### `agile.taskreport.services.scrum_records`

```python
def agile.taskreport.services.scrum_records()
```

### `agile.taskreport.services.shows`

```python
def agile.taskreport.services.shows(group, which)
```

Whether the pages draw the employees (`which` EMPLOYEES) or the interns (INTERNS) when `group` is asked for.

### `agile.taskreport.services.throughput`

```python
def agile.taskreport.services.throughput(start, end, work=None, source=KANBAN, interns=None)
```

Finished work over the period, as bars: [{'label', 'employees', 'interns', 'estimated'}].

A finished item is an intern's when its person is one; work with no person counts with the employees here, though no
card of a person lists it.

### `agile.taskreport.services.totals`

```python
def agile.taskreport.services.totals(start, end, source=KANBAN, work=None)
```

## `agile.taskreport.views`

The three Reporting Task pages and the one write they have: asking the AI agent to summarise a person.

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `report_bugs` | - |
| `report_overview` | - |
| `report_people` | - |
| `report_summary_create` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `GROUP_LABELS` | - | - |
| `PERIOD_CHOICES` | - | - |
| `SOURCE_LABELS` | - | - |

### `agile.taskreport.views.report_bugs`

```python
def agile.taskreport.views.report_bugs(request)
```

### `agile.taskreport.views.report_overview`

```python
def agile.taskreport.views.report_overview(request)
```

### `agile.taskreport.views.report_people`

```python
def agile.taskreport.views.report_people(request)
```

### `agile.taskreport.views.report_summary_create`

```python
def agile.taskreport.views.report_summary_create(request)
```

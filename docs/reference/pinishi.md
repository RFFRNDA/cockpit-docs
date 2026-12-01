# pinishi

## `pinishi.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BatchOwner` | Divisi yang memegang sebuah batch material. |
| `BodComment` | A BoD comment on a request to the BoD. |
| `BodRequest` | - |
| `BusinessProcess` | - |
| `Currency` | - |
| `FileNamesMixin` | Name and extension of an uploaded `file`, shared by the document models. |
| `HeldDiscussionChoice` | One numbered project a held message's sender was offered: "2" picks position 2, "ya" the only one. |
| `HeldDiscussionMessage` | A WhatsApp message the Diskusi Agent holds until its sender says which project it is for. |
| `HeldDocumentFiling` | The question a sender is answering about the files they sent to the Document Agent: where do these go. |
| `HeldProjectDocument` | A file sent over WhatsApp that waits for its sender to say which project, material or issue it is for. |
| `LeadTimeUnit` | - |
| `MaterialDocument` | Dokumen pendukung yang menempel ke satu batch material. |
| `MilestoneCashIn` | Cash-in plan and actual of one milestone, typed in on the Milestones tab. |
| `MilestoneProcess` | One step of a milestone's own process, shown in the Milestones tab. |
| `MilestoneProcessItem` | A line under a process: a detail (an attached PO, a document) or an approval step to tick off. |
| `MoM` | - |
| `MoMAgenda` | - |
| `Obstacle` | - |
| `ObstacleComment` | A comment on an issue, from the team or from the BoD. |
| `ObstacleDocument` | Supporting document for one issue: a vendor letter, a damage photo, minutes. |
| `ObstacleSeen` | When a user last opened a project's Obstacles tab, per user and project. |
| `PaymentInstallment` | One payment made toward a payment term (DP 20%, LC 80%, ...). |
| `PaymentInstrument` | Cara membayar. |
| `PaymentTerm` | Satu potong dari instrumen pembayaran sebuah aktivitas. |
| `Pic` | A named party that can own an issue and is neither an account nor a `BatchOwner` team. |
| `ProcurementOrigin` | Asal pengadaan sebuah batch material: dalam negeri atau diimpor. |
| `Project` | - |
| `ProjectAiReport` | Subclasses ai_core.AiReportBase directly (brand new table, no |
| `ProjectDiscussionAttachment` | A file in a discussion message: a picture, document, video or voice note. |
| `ProjectDiscussionMessage` | Pesan obrolan tim di kartu Diskusi tab Overview, satu utas per project. |
| `PurchasingActivity` | - |
| `PurchasingActivityComment` | - |
| `PurchasingPlan` | - |
| `RelatedDocument` | - |
| `SCurveData` | One month of a project's planned S-curve. |
| `ShipType` | What a project builds, e.g. "Frigate" or "Floating Dock". |
| `Shipment` | Satu pengiriman dari sebuah batch material. |
| `TaskPhase` | - |
| `TaskRegister` | - |
| `UrgencyLevel` | How soon a batch's goods are needed, or its lead time must start; read by `PurchasingPlan.urgency_level`. |
| `Yard` | A yard or site where a project's work happens; one project may use several. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `INSTRUMENT_STAGES` | - | - |
| `LEAD_TIME_STAGES` | - | - |
| `LEAD_TIME_UNIT_DAYS` | - | - |
| `PROCUREMENT_ORIGIN_STAGES` | - | - |
| `SHIPMENT_STAGES` | - | - |
| `SINGKATAN_TAHAP` | - | - |
| `STAGE_OWNER` | - | - |
| `URGENCY_HIGH_DAYS` | - | - |
| `URGENCY_MEDIUM_DAYS` | - | - |

### `class pinishi.models.BatchOwner`

```python
class BatchOwner
```

**Bases:** `models.TextChoices`

Divisi yang memegang sebuah batch material.

Diambil dari daftar material proyek berjalan, tempat tiap baris memang
menyebut salah satu dari ketiganya. Berpilihan supaya "Rantai pasok",
"rantai pasok", dan "R. Pasok" tidak jadi tiga pemilik berbeda yang tidak
bisa disaring.

Menambah divisi baru nanti cuma AlterField choices, no-op di Postgres.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DESIGN` | - | - |
| `RANTAI_PASOK` | - | - |
| `TREASURY` | - | - |

### `class pinishi.models.BodComment`

```python
class BodComment
```

**Bases:** `models.Model`

A BoD comment on a request to the BoD.

BoD comments on an issue live in `ObstacleComment` (channel BoD), next to
the team's: one table per thing commented on, so no row can point at two
parents or none.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `bod_request` | - | - |
| `comment` | - | - |
| `created_at` | - | - |
| `project_id` | - | - |
| `updated_at` | - | - |

### `class pinishi.models.BodRequest`

```python
class BodRequest
```

**Bases:** `ResolvedRequest`, `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `NOT_SUBMITTED` | - | - |
| `category` | - | - |
| `description` | - | - |
| `is_resolved` | - | - |
| `project` | - | - |
| `req_number` | - | - |
| `status` | - | - |
| `target_date` | - | - |
| `title` | - | - |

### `class pinishi.models.BusinessProcess`

```python
class BusinessProcess
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BIDDING` | - | - |
| `CONTRACT` | - | - |
| `CUSTOM_CLEARANCE` | - | - |
| `ETA_PAL` | - | - |
| `ETA_PORT` | - | - |
| `LC_OPENED` | - | - |
| `OPEN_LC` | - | - |
| `OPEN_SKBDN` | - | - |
| `PAYMENT` | - | - |
| `PR` | - | - |
| `PRODUCTION` | - | - |
| `QUOTATION` | - | - |
| `RECEIVING` | - | - |
| `SHIPMENT_DOCUMENT` | - | - |
| `SHIPMENT_ETD` | - | - |
| `SKBDN_OPENED` | - | - |

### `class pinishi.models.Currency`

```python
class Currency
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `EUR` | - | - |
| `IDR` | - | - |
| `USD` | - | - |

### `class pinishi.models.FileNamesMixin`

```python
class FileNamesMixin
```

Name and extension of an uploaded `file`, shared by the document models.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `doc_type` | - | 'pdf', 'picture', 'video', 'audio', ...: the kind the Marketing and Localization documents read too. |
| `file_extension` | - | - |
| `file_name` | - | - |

### `class pinishi.models.HeldDiscussionChoice`

```python
class HeldDiscussionChoice
```

**Bases:** `models.Model`

One numbered project a held message's sender was offered: "2" picks position 2, "ya" the only one.

Rows, not a list on the held message, so the number the sender reads is the project they get even when
their projects' order changes before they answer.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `held` | - | - |
| `own` | - | - |
| `position` | - | - |
| `project` | - | - |
| `reply_to` | - | - |

### `class pinishi.models.HeldDiscussionMessage`

```python
class HeldDiscussionMessage
```

**Bases:** `models.Model`

A WhatsApp message the Diskusi Agent holds until its sender says which project it is for.

One row per held WhatsApp message, read back only for the same sender in the same chat, so one person's
"ya" never releases another's. Past `discussion_agent.HOLD_FOR` a row loses its file, and goes when its
sender writes again and is told it was not sent. A file goes with its row (`signals`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `chat_id` | - | - |
| `created_at` | - | - |
| `file` | - | - |
| `message` | - | - |
| `wa_message_id` | - | - |

### `class pinishi.models.HeldDocumentFiling`

```python
class HeldDocumentFiling
```

**Bases:** `models.Model`

The question a sender is answering about the files they sent to the Document Agent: where do these go.

One row per sender and WhatsApp chat (the constraint is what makes "the newest question wins"), read back only
for the same sender in the same chat. It holds the answers so far; the files wait in `HeldProjectDocument`.
A row is dropped after `secretary.sessions.GAP` of silence, and its files with it (`signals`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `author` | - | - |
| `chat_id` | - | - |
| `kind` | - | - |
| `obstacle` | - | - |
| `options` | - | - |
| `process_type` | - | - |
| `project` | - | - |
| `purchasing_plan` | - | - |
| `question` | - | - |
| `step` | - | - |
| `target` | - | The batch or the issue chosen, by its kind; None before the choice or once it is deleted. |
| `updated_at` | - | - |

### `class pinishi.models.HeldProjectDocument`

```python
class HeldProjectDocument
```

**Bases:** `models.Model`

A file sent over WhatsApp that waits for its sender to say which project, material or issue it is for.

Kept apart from the project's documents until then: nothing reaches a Documents tab unanswered. The file goes
with its row (`signals`); a document or a Diskusi message it becomes keeps a copy under its own folder.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `file` | - | - |
| `filing` | - | - |
| `summary` | - | - |
| `wa_message_id` | - | - |

### `class pinishi.models.LeadTimeUnit`

```python
class LeadTimeUnit
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BULAN` | - | - |
| `HARI` | - | - |
| `MINGGU` | - | - |

### `class pinishi.models.MaterialDocument`

```python
class MaterialDocument
```

**Bases:** `FileNamesMixin`, `models.Model`

Dokumen pendukung yang menempel ke satu batch material.

Terpisah dari `RelatedDocument`, yang menempel langsung ke project dan
dipakai tab MoM. Tab Documents tingkat project membaca lewat
`purchasing_plan__project`, bukan lewat FK project langsung -- supaya
dokumen tidak pernah lepas dari material yang mengunggahnya, dan daftar
tingkat project tinggal agregat dari FK ini.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `file` | - | - |
| `process_type` | - | - |
| `project` | - | - |
| `purchasing_plan` | - | - |
| `summary` | - | - |
| `updated_at` | - | - |
| `uploaded_by` | - | - |
| `wa_message_id` | - | - |

### `class pinishi.models.MilestoneCashIn`

```python
class MilestoneCashIn
```

**Bases:** `models.Model`

Cash-in plan and actual of one milestone, typed in on the Milestones tab.

A table of its own, 1:1 with the milestone, not columns on `TaskRegister`:
most schedule rows are not milestones and carry no money. Typed by hand
until the termin data kept in IM4 / Cash In is linked; the tab reads only
this table, so that link can replace the typing without touching the page.
Totals are summed per currency, never across.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `Currency` | - | - |
| `actual_amount` | - | - |
| `currency` | - | - |
| `milestone` | - | - |
| `plan_amount` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class pinishi.models.MilestoneProcess`

```python
class MilestoneProcess
```

**Bases:** `models.Model`

One step of a milestone's own process, shown in the Milestones tab.

Steps are data, not code: every milestone (a `TaskRegister` marked
`is_milestone`) carries its own list, and two milestones need not share a
single step name or count. The columns follow the checkpoint sheets kept
per milestone (No, Dokumen, PIC, Proses Approval, Checklist, Keterangan).

Status is stored, not derived from dates: it is a checklist call made by a
person, and those sheets carry no dates to derive it from. A sheet column
with no field here lands in `extra` as label -> value, so a milestone that
tracks something else still shows it without a migration. Details and
approval steps are `MilestoneProcessItem` rows, edited in place on the tab.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `approval_items` | - | - |
| `completed_on` | - | - |
| `detail_items` | - | - |
| `due_date` | - | - |
| `extra` | - | - |
| `milestone` | - | - |
| `name` | - | - |
| `notes` | - | - |
| `pic` | - | - |
| `seq` | - | - |
| `status` | - | - |
| `status_note` | - | - |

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

### `class pinishi.models.MilestoneProcessItem`

```python
class MilestoneProcessItem
```

**Bases:** `models.Model`

A line under a process: a detail (an attached PO, a document) or an approval step to tick off.

One table for both, told apart by `kind`: they are the same shape and are
edited the same way on the page; only approval steps use `done`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `done` | - | - |
| `kind` | - | - |
| `process` | - | - |
| `seq` | - | - |
| `text` | - | - |

### `class pinishi.models.MoM`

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

### `class pinishi.models.MoMAgenda`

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

### `class pinishi.models.Obstacle`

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
| `pic_team` | - | - |
| `pic_user` | - | - |
| `process_type` | - | - |
| `project` | - | - |
| `purchasing_plan` | - | - |
| `stage_label` | - | Nama tahap yang terbaca orang, atau None kalau tahapnya tidak diisi. |
| `what_isu` | - | - |
| `when_dampak` | - | - |
| `where_lokasi` | - | - |
| `why_akar_masalah` | - | - |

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

### `class pinishi.models.ObstacleComment`

```python
class ObstacleComment
```

**Bases:** `models.Model`

A comment on an issue, from the team or from the BoD.

Both threads were rows of two tables (this one and `BodComment`) that the
feed merged anyway; 0052 moved the BoD ones here under `channel`.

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

### `class pinishi.models.ObstacleDocument`

```python
class ObstacleDocument
```

**Bases:** `FileNamesMixin`, `models.Model`

Supporting document for one issue: a vendor letter, a damage photo, minutes.

Not a `MaterialDocument`: an issue need not name a batch, and the evidence
for an issue belongs to the issue, not to whichever batch it mentions.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `file` | - | - |
| `obstacle` | - | - |
| `summary` | - | - |
| `uploaded_by` | - | - |
| `wa_message_id` | - | - |

### `class pinishi.models.ObstacleSeen`

```python
class ObstacleSeen
```

**Bases:** `models.Model`

When a user last opened a project's Obstacles tab, per user and project.

Per user so one person opening the tab does not clear the badge for others.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `project` | - | - |
| `seen_at` | - | - |
| `user` | - | - |

### `class pinishi.models.PaymentInstallment`

```python
class PaymentInstallment
```

**Bases:** `models.Model`

One payment made toward a payment term (DP 20%, LC 80%, ...).

A term is often paid in parts, so each part is its own row: the amount and
the date of every payment stay readable, and adding one never overwrites
another.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `currency` | - | - |
| `paid_on` | - | - |
| `payment_term` | - | - |
| `project_id` | - | - |

### `class pinishi.models.PaymentInstrument`

```python
class PaymentInstrument
```

**Bases:** `models.TextChoices`

Cara membayar.

Berpilihan, bukan teks bebas, supaya "SKBDN", "Proses SKBDN", dan "skbdn"
tidak jadi tiga hal berbeda yang tidak bisa disaring maupun dihitung.
Menambah instrumen baru nanti cuma AlterField choices, no-op di Postgres.

Satu aktivitas boleh memakai lebih dari satu instrumen sekaligus --
lihat `PaymentTerm` untuk kasus itu.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DP` | - | - |
| `LC` | - | - |
| `SKBDN` | - | - |
| `TT` | - | - |

### `class pinishi.models.PaymentTerm`

```python
class PaymentTerm
```

**Bases:** `models.Model`

Satu potong dari instrumen pembayaran sebuah aktivitas.

The only place an activity's instrument is stored: a single instrument is
one term at 100%, a split one (DP 15% + LC 85%) is one term per
instrument. The activity's own `payment_instrument` column was read only
while no term existed, so the two could disagree; migration 0052 moved it
here and 0053 dropped it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `instrument` | - | - |
| `paid_totals` | - | `(currency, total)` of the installments paid so far, one per currency, never summed across. |
| `percentage` | - | - |
| `persen_ringkas` | - | Persentase tanpa nol di belakang koma, mis. "15" bukan "15.00". |
| `project_id` | - | - |
| `purchasing_activity` | - | - |

### `class pinishi.models.Pic`

```python
class Pic
```

**Bases:** `NamedLookup`

A named party that can own an issue and is neither an account nor a `BatchOwner` team.

People with an account own an issue through `Obstacle.pic_user` (so a
renamed account keeps its issues), and the batch owner divisions through
`Obstacle.pic_team`, so one division is not also a row here.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class pinishi.models.ProcurementOrigin`

```python
class ProcurementOrigin
```

**Bases:** `models.TextChoices`

Asal pengadaan sebuah batch material: dalam negeri atau diimpor.

Beda dari instrumen pembayaran (DP/LC/SKBDN/TT di PurchasingActivity):
instrumen menyebut caranya dibayar -- LC hampir selalu untuk impor, tapi
itu kebiasaan, bukan aturan. Field ini eksplisit disaring dan ditampilkan
sendiri, tidak ditebak dari instrumen yang dipilih di stage pembayaran.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `IMPORT` | - | - |
| `LOCAL` | - | - |

### `class pinishi.models.Project`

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
| `progress` | - | - |
| `project_manager` | - | - |
| `ship_type` | - | - |
| `start_date` | - | - |
| `status` | - | - |
| `telegram_chat_id` | - | - |
| `thumbnail` | - | - |
| `yards` | - | - |

### `class pinishi.models.ProjectAiReport`

```python
class ProjectAiReport
```

**Bases:** `AiReportBase`

Subclasses ai_core.AiReportBase directly (brand new table, no
migration risk) -- same pattern as marketing.ProjectAiReport.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `insights_data` | - | - |
| `project` | - | - |
| `warnings_data` | - | - |

### `class pinishi.models.ProjectDiscussionAttachment`

```python
class ProjectDiscussionAttachment
```

**Bases:** `FileNamesMixin`, `models.Model`

A file in a discussion message: a picture, document, video or voice note.

Rows of their own, like `ObstacleDocument`: WhatsApp sends one file per message, but nothing about a
message limits it to one.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DOCUMENT` | - | - |
| `KIND_LABELS` | - | - |
| `VOICE_NOTE` | - | - |
| `file` | - | - |
| `kind_label` | - | - |
| `message` | - | - |

### `class pinishi.models.ProjectDiscussionMessage`

```python
class ProjectDiscussionMessage
```

**Bases:** `models.Model`

Pesan obrolan tim di kartu Diskusi tab Overview, satu utas per project.

Penulis disimpan sebagai FK: sisi bubble ditentukan dari penulisnya, dan
username yang berganti tidak boleh memindahkan pesan lama ke sisi orang lain.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ATTACHED` | - | - |
| `SNIPPET` | - | - |
| `author` | - | - |
| `created_at` | - | - |
| `edited_at` | - | - |
| `message` | - | - |
| `needs_text` | - | A message must say something unless it carries a file, as a picture or voice note is sent. |
| `project` | - | - |
| `reply_to` | - | - |
| `snippet` | - | - |
| `wa_message_id` | - | - |

### `class pinishi.models.PurchasingActivity`

```python
class PurchasingActivity
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `description` | - | - |
| `is_complete` | - | - |
| `leadtime` | - | - |
| `obstacle` | - | - |
| `payment_instrument` | - | The instrument when the payment is not split, else None (read by the feed and forms). |
| `pic` | - | - |
| `process_label` | - | Nama langkah di layar, dengan instrumen menggantikan daftar di kurung. |
| `process_type` | - | - |
| `project_id` | - | - |
| `purchasing_plan` | - | - |
| `shipment` | - | - |
| `status` | - | - |
| `status_label` | - | - |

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

### `class pinishi.models.PurchasingActivityComment`

```python
class PurchasingActivityComment
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `activity` | - | - |
| `author` | - | - |
| `comment` | - | - |
| `created_at` | - | - |
| `project_id` | - | - |
| `updated_at` | - | - |

### `class pinishi.models.PurchasingPlan`

```python
class PurchasingPlan
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `activities_in_order` | - | Aktivitas batch ini menurut urutan dicatat. |
| `actual_start` | - | - |
| `arrival` | - | Keadaan kedatangan batch, dibaca dari pengirimannya saja. |
| `arrived_late` | - | A shipment arrived after its own use date (`Shipment.used_date`); the purchasing Gantt's late actual bar. |
| `awaited_own_shipment` | - | `awaited_shipment` when its own use date, not the batch's, is the one the batch is due by; else None. |
| `awaited_shipment` | - | The shipment still on its way that is needed first, or None (no shipment, or every one arrived). |
| `batch_activities` | - | Steps shared by every shipment of this batch (no shipment chosen), in recorded order. |
| `chain_percent` | - | Posisi batch ini di sepanjang rantai, dalam persen. |
| `expedite` | - | - |
| `funding_progress` | - | - |
| `funding_received` | - | - |
| `funding_status` | - | - |
| `funding_target` | - | - |
| `investment_project` | - | - |
| `is_overdue` | - | Tanggal pakai yang ditunggu sudah lewat. |
| `lead_time` | - | - |
| `lead_time_days` | - | Lead time dalam hari, atau None kalau belum berbentuk angka. |
| `lead_time_display` | - | Lead time yang terbaca orang, dari angka kalau ada. |
| `lead_time_started` | - | Production or a later stage is recorded on the batch, or a shipment arrived, so the lead time runs. |
| `lead_time_unit` | - | - |
| `lead_time_value` | - | - |
| `material` | - | - |
| `milestone` | - | - |
| `needs_expedite_highlight` | - | Batch percepatan yang barangnya belum lengkap tiba. |
| `next_used_date` | - | When the goods still on the way are first needed, or None once every shipment arrived. |
| `open_issues` | - | Isu register yang menunjuk batch ini dan belum ditutup. |
| `pic` | - | - |
| `po_number` | - | - |
| `procurement_origin` | - | - |
| `procurement_path` | - | Seluruh tahap pengadaan, berikut mana yang sudah punya catatan. |
| `procurement_start` | - | - |
| `project` | - | - |
| `seq` | - | - |
| `sequence_used_target_date` | - | - |
| `sequence_used_target_event` | - | - |
| `shipment_groups` | - | `(shipment, its own steps)` per shipment, read from the prefetched relations only. |
| `stage_issues` | - | Kendala yang tercatat pada tahap-tahap batch ini. |
| `stage_now` | - | Nama tahap yang sedang berjalan, untuk dibaca tanpa memecahkan kode titik. |
| `stage_owner` | - | The team holding the stage running now (`STAGE_OWNER`), the one chased when the batch sits still; None |
| `stages_complete` | - | Berapa tahap yang sudah ditandai tuntas, dari berapa yang tercatat. |
| `start_by` | - | The last day the lead time can start for the goods to arrive by `next_used_date`, or None. |
| `start_step` | - | The `BusinessProcess` stage that `start_by` is the deadline for, or None while there is no `start_by`. |
| `supplier` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `days_late` | The most a shipment not yet arrived is late by (`Shipment.days_late`), or the batch's own date while it has |
| `projected_arrival` | Tanggal paling cepat barangnya bisa tiba selama lead time-nya belum berjalan, atau None. |
| `save` | - |
| `shipment_path` | Rantai tahap satu pengiriman batch ini. |
| `urgency_level` | `UrgencyLevel` from how near `next_used_date` and `start_by` are, or None when neither is near. |

##### `clean`

```python
def clean()
```

##### `days_late`

```python
def days_late(today)
```

The most a shipment not yet arrived is late by (`Shipment.days_late`), or the batch's own date while it has
no shipment. Every reader of "late" goes through here, so the batch's late mark and the shipment card's
"lewat tenggat" read one rule.

##### `projected_arrival`

```python
def projected_arrival(today)
```

Tanggal paling cepat barangnya bisa tiba selama lead time-nya belum berjalan, atau None.

Lead time dibaca seperti tim pengadaan membacanya: produksi ditambah
pengiriman, berjalan sesudah pembayaran. Batch yang belum punya catatan
di Production atau tahap sesudahnya karena itu tiba paling cepat `today`
ditambah lead time-nya. None begitu tahap itu tercatat, kalau lead time
belum berbentuk angka, atau kalau barangnya sudah lengkap tiba.

##### `save`

```python
def save(*args, **kwargs)
```

##### `shipment_path`

```python
def shipment_path(shipment)
```

Rantai tahap satu pengiriman batch ini.

Aktivitas tanpa pengiriman (tahap batch, dan catatan lama sebelum
pengiriman bisa dipilih) berlaku untuk semua pengirimannya; aktivitas
yang menunjuk satu pengiriman hanya berlaku untuknya. Tahap terakhir
dijaga kedatangan pengiriman itu sendiri, bukan kedatangan batch.

##### `urgency_level`

```python
def urgency_level(today)
```

`UrgencyLevel` from how near `next_used_date` and `start_by` are, or None when neither is near.

Critical: the use date passed, or the goods cannot arrive in time even if everything starts today
(`projected_arrival`); a passed `start_by` is that second case. High and medium: the nearer of the two
dates within `URGENCY_HIGH_DAYS` or `URGENCY_MEDIUM_DAYS`.

### `class pinishi.models.RelatedDocument`

```python
class RelatedDocument
```

**Bases:** `FileNamesMixin`, `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `file` | - | - |
| `project` | - | - |
| `summary` | - | - |
| `title` | - | - |
| `updated_at` | - | - |

### `class pinishi.models.SCurveData`

```python
class SCurveData
```

**Bases:** `models.Model`

One month of a project's planned S-curve.

The month is a date (the first of the month), not a label: labels held no
year, so a project crossing a year had two "Mei" rows and readers picked
whichever came last. Rows migration 0052 could not date (label unreadable,
or a project with no start date) keep `period` empty and are left out of
every reading.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `cost_progress` | - | - |
| `label` | - | - |
| `period` | - | - |
| `project` | - | - |
| `work_progress` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class pinishi.models.ShipType`

```python
class ShipType
```

**Bases:** `NamedLookup`

What a project builds, e.g. "Frigate" or "Floating Dock".

### `class pinishi.models.Shipment`

```python
class Shipment
```

**Bases:** `models.Model`

Satu pengiriman dari sebuah batch material.

Ada batch yang datang sekali dan ada yang dicicil, dan yang dicicil tidak
bisa dinyatakan oleh satu kolom tanggal: "Shipment 1 tiba September,
Shipment 2 masih rencana" butuh dua tanggal rencana dan dua tanggal tiba.

This is the only place an arrival is recorded: a batch delivered at once
has one shipment. The batch's own `actual_end` column answered the same
question for batches without rows here and was dropped in 0053.

Yang TIDAK bisa dijawab tabel ini: berapa banyak barang yang sudah datang.
Tidak ada kolom kuantitas di mana pun, jadi "1 dari 2" berarti satu
pengiriman dari dua, bukan separuh volumenya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_date` | - | - |
| `chain_percent` | - | - |
| `has_arrived` | - | - |
| `is_overdue` | - | - |
| `note` | - | - |
| `planned_date` | - | - |
| `procurement_path` | - | - |
| `project_id` | - | - |
| `purchasing_plan` | - | - |
| `seq` | - | - |
| `stage_now` | - | - |
| `use_label` | - | How the line under a batch target and the AI comparison name this shipment's own use date. |
| `used_date` | - | - |
| `used_target_date` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `days_late` | Days `used_date` is behind `today` while the goods have not arrived, else 0. |

##### `days_late`

```python
def days_late(today)
```

Days `used_date` is behind `today` while the goods have not arrived, else 0.

### `class pinishi.models.TaskPhase`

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
| `PHASE6` | - | - |
| `PHASE7` | - | - |

### `class pinishi.models.TaskRegister`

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
| `is_milestone` | - | - |
| `kuantitas` | - | - |
| `mulai` | - | - |
| `phase` | - | - |
| `pic` | - | - |
| `project` | - | - |
| `selesai` | - | - |
| `tahapan` | - | - |
| `task_no` | - | - |

### `class pinishi.models.UrgencyLevel`

```python
class UrgencyLevel
```

**Bases:** `models.TextChoices`

How soon a batch's goods are needed, or its lead time must start; read by `PurchasingPlan.urgency_level`.

Not "Tinggi"/"Sedang": the AI insights on the same dashboard rate risk with those words, and a batch two
weeks out is a medium risk there. "Kritis" is shared with the AI card status: both are the worst state (BAD)
of what they rate, so the word never ranks one thing two ways.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CRITICAL` | - | - |
| `HIGH` | - | - |
| `MEDIUM` | - | - |

### `class pinishi.models.Yard`

```python
class Yard
```

**Bases:** `NamedLookup`

A yard or site where a project's work happens; one project may use several.

## `pinishi.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AuthorOrModerator` | A comment's author edits and deletes it; so does whoever may delete on this tab. |
| `BodCommentDeleteView` | Hapus komentar, pulang ke project tempat komentarnya tampil. |
| `BodCommentUpdateView` | - |
| `BodRequestCreateView` | - |
| `BodRequestDeleteView` | - |
| `BodRequestUpdateView` | - |
| `FormIsuTersempit` | Menyiapkan form isu dari layar tempat tombolnya ditekan. |
| `MilestoneCashInView` | Cash-in plan and actual of one milestone; the first save creates its row. |
| `MilestoneProcessCreateView` | - |
| `MilestoneProcessDeleteView` | - |
| `MilestoneProcessUpdateView` | - |
| `MilestoneProcessViewMixin` | A process reaches its project through its milestone, and lands back with that milestone open. |
| `ObstacleCommentDeleteView` | - |
| `ObstacleCommentUpdateView` | - |
| `ObstacleCreateView` | - |
| `ObstacleDeleteView` | - |
| `ObstacleUpdateView` | - |
| `PaymentInstallmentCreateView` | - |
| `PaymentInstallmentDeleteView` | - |
| `PaymentInstallmentUpdateView` | - |
| `PaymentInstallmentViewMixin` | - |
| `PaymentTermCreateView` | - |
| `PaymentTermDeleteView` | - |
| `PaymentTermUpdateView` | - |
| `ProjectCreateView` | - |
| `ProjectDeleteView` | - |
| `ProjectUpdateView` | - |
| `PulangKeProjectIni` | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| `PulangKeProjectTerkait` | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| `PurchasingActivityCommentDeleteView` | - |
| `PurchasingActivityCommentUpdateView` | - |
| `PurchasingActivityCreateView` | - |
| `PurchasingActivityDeleteView` | - |
| `PurchasingActivityUpdateView` | - |
| `PurchasingPlanCreateView` | - |
| `PurchasingPlanDeleteView` | - |
| `PurchasingPlanUpdateView` | - |
| `ShipmentCreateView` | - |
| `ShipmentDeleteView` | - |
| `ShipmentUpdateView` | - |
| `TaskRegisterCreateView` | - |
| `TaskRegisterDeleteView` | - |
| `TaskRegisterUpdateView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `add_comment` | A BoD comment on a BoD request; one on an issue has its own route, so each answers to its tab's scope. |
| `add_material_document` | Unggah dokumen ke satu batch material, dari drawer di tab Materials. |
| `add_obstacle_bod_comment` | A BoD comment on an issue: the BoD channel of its thread, shown on the issue tracker. |
| `add_obstacle_comment` | - |
| `add_obstacle_document` | Upload a document to one issue, from the issue's drawer in the Issues tab. |
| `add_project_discussion_message` | - |
| `add_purchasing_activity_comment` | - |
| `agent_source` | Tautan sumber di kartu laporan agent: tab, halaman, dan baris yang tepat. |
| `ai_analysis_api` | API endpoint to run AI analysis for a specific project. |
| `change_log_all_projects` | - |
| `dashboard` | - |
| `delete_document` | - |
| `delete_material_document` | Hapus dokumen material. Sengaja POST-only, dikonfirmasi lewat `cspConfirm`. |
| `delete_mom_api` | - |
| `delete_obstacle_document` | - |
| `delete_project_discussion_message` | - |
| `discussion_context` | Potongan terbaru kartu Diskusi berikut jumlah pesan yang tidak ikut. |
| `discussion_done` | Jawaban sesudah pesan disimpan. |
| `discussion_etag` | - |
| `issue_tracker` | - |
| `manual` | The module manual, with the late and urgency rules in the words the dashboard uses. |
| `milestone_item_add` | - |
| `milestone_item_delete` | - |
| `milestone_item_update` | Rename or tick one item. The whole item form is posted each time, so `done` is its current state. |
| `milestone_process_status` | - |
| `mom_detail_api` | - |
| `nama_pengguna_aktif` | Username untuk pemilih sebutan di kotak komentar. |
| `origin_page` | Halaman asal pengguna kalau ia halaman pinishi milik `project_id`, selain itu None. |
| `own_discussion_message` | Pesan milik pengguna yang login; milik orang lain dijawab 404. |
| `project_discussion` | Isi log kartu Diskusi, dibaca ulang skrip kartunya tiap beberapa detik. |
| `project_mom` | - |
| `resolve_bod_request` | - |
| `resolve_obstacle` | - |
| `save_mom_api` | - |
| `sees_all_projects_history` | - |
| `task_no_check` | Cek apakah nomor task sudah dipakai pada project tujuan. |
| `update_project_discussion_message` | - |
| `urgent_chunk` | One slice of the Overview's urgent-material list, plus where the next one starts. |
| `urgent_materials_chunk` | Next items for the urgent-material list's infinite scroll on the Overview. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DISCUSSION_LIMIT` | - | - |
| `ORIGIN_PAGES` | - | - |
| `URGENT_CHUNK_SIZE` | - | - |
| `logger` | - | - |

### `class pinishi.views.AuthorOrModerator`

```python
class AuthorOrModerator
```

**Bases:** `AuthorOnly`

A comment's author edits and deletes it; so does whoever may delete on this tab.

The delete permission of the route's scope is the moderator's mark, as it
was before comments carried an author: the address then let any writer of
the module through, and the issue tracker drew delete for `can_delete`.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `moderates` | - |

##### `moderates`

```python
def moderates(user)
```

### `class pinishi.views.BodCommentDeleteView`

```python
class BodCommentDeleteView
```

**Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `DeleteView`

Hapus komentar, pulang ke project tempat komentarnya tampil.

Tujuannya tidak boleh dibaca dari `Referer`. Halaman konfirmasi tersendiri
(GET) masih bisa dibuka, dan tombol "Ya, Hapus" di sana
mem-POST ke alamat halaman konfirmasi itu juga -- jadi `Referer` menunjuk
halaman yang, begitu komentarnya terhapus, membalas 404. Lihat
md_files/design/13-tujuan-sesudah-simpan.md §3.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.BodCommentUpdateView`

```python
class BodCommentUpdateView
```

**Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `UpdateView`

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

### `class pinishi.views.BodRequestCreateView`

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

### `class pinishi.views.BodRequestDeleteView`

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

### `class pinishi.views.BodRequestUpdateView`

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

### `class pinishi.views.FormIsuTersempit`

```python
class FormIsuTersempit
```

Menyiapkan form isu dari layar tempat tombolnya ditekan.

Dua hal disiapkan: dropdown batch dipersempit ke project yang sedang dibuka,
dan batch berikut tahapnya diisikan lebih dulu kalau tautannya membawa
keduanya. Kartu batch di panel material sudah tahu keduanya, jadi menuntut
orang memilih ulang di form cuma menyalin apa yang sudah di layar.

Bersandar pada query string di sini tidak menyentuh larangan di
md_files/design/13-tujuan-sesudah-simpan.md §3: yang dilarang di sana tujuan
**sesudah simpan**, sedangkan yang disiapkan di sini isi form sebelum
disimpan. Nilai yang salah kiriman tidak lolos jadi data, karena
`Obstacle.clean()` memeriksa ulang batchnya pada apa yang dikirim.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_form_kwargs` | - |
| `get_initial` | - |
| `project_form` | - |

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

##### `get_initial`

```python
def get_initial()
```

##### `project_form`

```python
def project_form()
```

### `class pinishi.views.MilestoneCashInView`

```python
class MilestoneCashInView
```

**Bases:** `PulangKeProjectTerkait`, `UpdateView`

Cash-in plan and actual of one milestone; the first save creates its row.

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
| `get_object` | - |
| `project_id_tujuan` | - |
| `tab_tujuan_aktif` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_object`

```python
def get_object(queryset=None)
```

##### `project_id_tujuan`

```python
def project_id_tujuan()
```

##### `tab_tujuan_aktif`

```python
def tab_tujuan_aktif()
```

### `class pinishi.views.MilestoneProcessCreateView`

```python
class MilestoneProcessCreateView
```

**Bases:** `MilestoneProcessViewMixin`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_form_kwargs` | - |
| `get_initial` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

##### `get_initial`

```python
def get_initial()
```

### `class pinishi.views.MilestoneProcessDeleteView`

```python
class MilestoneProcessDeleteView
```

**Bases:** `MilestoneProcessViewMixin`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

### `class pinishi.views.MilestoneProcessUpdateView`

```python
class MilestoneProcessUpdateView
```

**Bases:** `MilestoneProcessViewMixin`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_form_kwargs` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

### `class pinishi.views.MilestoneProcessViewMixin`

```python
class MilestoneProcessViewMixin
```

**Bases:** `PulangKeProjectTerkait`

A process reaches its project through its milestone, and lands back with that milestone open.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_project_id` | - |
| `milestone_from_link` | The milestone named by `?milestone=` on the Add link, or None. |
| `project_id_tujuan` | - |
| `tab_tujuan_aktif` | - |

##### `form_project_id`

```python
def form_project_id()
```

##### `milestone_from_link`

```python
def milestone_from_link()
```

The milestone named by `?milestone=` on the Add link, or None.

##### `project_id_tujuan`

```python
def project_id_tujuan()
```

##### `tab_tujuan_aktif`

```python
def tab_tujuan_aktif()
```

### `class pinishi.views.ObstacleCommentDeleteView`

```python
class ObstacleCommentDeleteView
```

**Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.ObstacleCommentUpdateView`

```python
class ObstacleCommentUpdateView
```

**Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `UpdateView`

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

### `class pinishi.views.ObstacleCreateView`

```python
class ObstacleCreateView
```

**Bases:** `FormIsuTersempit`, `PulangKeProjectTerkait`, `CreateView`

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

### `class pinishi.views.ObstacleDeleteView`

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

### `class pinishi.views.ObstacleUpdateView`

```python
class ObstacleUpdateView
```

**Bases:** `FormIsuTersempit`, `PulangKeProjectTerkait`, `UpdateView`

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

### `class pinishi.views.PaymentInstallmentCreateView`

```python
class PaymentInstallmentCreateView
```

**Bases:** `PaymentInstallmentViewMixin`, `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `title` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_initial` | - |

##### `get_initial`

```python
def get_initial()
```

### `class pinishi.views.PaymentInstallmentDeleteView`

```python
class PaymentInstallmentDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.PaymentInstallmentUpdateView`

```python
class PaymentInstallmentUpdateView
```

**Bases:** `PaymentInstallmentViewMixin`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `title` | - | - |

### `class pinishi.views.PaymentInstallmentViewMixin`

```python
class PaymentInstallmentViewMixin
```

**Bases:** `PulangKeProjectTerkait`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |
| `title` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class pinishi.views.PaymentTermCreateView`

```python
class PaymentTermCreateView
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

### `class pinishi.views.PaymentTermDeleteView`

```python
class PaymentTermDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.PaymentTermUpdateView`

```python
class PaymentTermUpdateView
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

### `class pinishi.views.ProjectCreateView`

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

### `class pinishi.views.ProjectDeleteView`

```python
class ProjectDeleteView
```

**Bases:** `RefuseProtectedDeleteMixin`, `PulangKeProjectIni`, `DeleteView`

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

### `class pinishi.views.ProjectUpdateView`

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

### `class pinishi.views.PulangKeProjectIni`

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

### `class pinishi.views.PulangKeProjectTerkait`

```python
class PulangKeProjectTerkait
```

`success_url` yang menyebut project dari objek yang barusan disimpan.

Route `pinishi:dashboard` tidak menyebut project, dan `dashboard()` di atas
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
butuh tujuan, dan di situ `pinishi:dashboard` justru jawaban yang benar --
memang tidak ada project yang bisa disebut.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `tab_tujuan` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_project_id` | Project milik record yang sedang dikerjakan halaman ini. |
| `get_context_data` | - |
| `get_initial` | - |
| `get_success_url` | - |
| `origin_candidate` | Halaman asal kiriman klien, belum disaring. |
| `parent_project_id` | Project of the parent record an Add link prefilled (`?purchasing_plan_id=`, ...). |
| `project_id_tujuan` | - |
| `tab_tujuan_aktif` | Panel tujuan untuk objek ini. |
| `url_batal` | Tujuan tombol Batal, dikirim ke template lewat `cancel_url`. |
| `url_project` | - |

##### `form_project_id`

```python
def form_project_id()
```

Project milik record yang sedang dikerjakan halaman ini.

Selama objeknya ada, dari objeknya; pada `UpdateView` dan `DeleteView`
objek itu sudah terisi saat halaman dirender. `CreateView` belum punya
objek, dan di situ sumbernya cuma `?project_id=` yang dibawa tautan
Tambah di dashboard. Parameter yang tidak dikirim atau tidak berupa
angka dianggap tidak ada.

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_initial`

```python
def get_initial()
```

##### `get_success_url`

```python
def get_success_url()
```

##### `origin_candidate`

```python
def origin_candidate()
```

Halaman asal kiriman klien, belum disaring.

Saat halaman form dibuka (GET), `Referer` memang halaman tempat tombolnya
ditekan. Saat form dikirim (POST), `Referer` adalah halaman form itu
sendiri (md_files/design/13-tujuan-sesudah-simpan.md §3), jadi yang
dibaca field `next` yang dibawa form sejak ia dibuka.

##### `parent_project_id`

```python
def parent_project_id()
```

Project of the parent record an Add link prefilled (`?purchasing_plan_id=`, ...).

Add links under a batch or an activity name that parent, not the project.
Without this, Batal fell back to the module landing, which opens the
first project instead of the one the user was in.

##### `project_id_tujuan`

```python
def project_id_tujuan()
```

##### `tab_tujuan_aktif`

```python
def tab_tujuan_aktif()
```

Panel tujuan untuk objek ini.

Sebagian besar view menjawabnya dari kelasnya, karena jenis record-nya
sudah menentukan panelnya. Yang tidak: komentar yang bisa menempel ke
dua jenis induk, dan di situ panelnya baru diketahui dari objeknya.

##### `url_batal`

```python
def url_batal()
```

Tujuan tombol Batal, dikirim ke template lewat `cancel_url`.

Halaman form punya dua jalan keluar dan keduanya harus mendarat di
tempat yang sama: Batal yang menunjuk landing modul membatalkan
sekaligus memindahkan pengguna ke project lain -- persis kerugian yang
dihindari `get_success_url()` di atas. Karena itu urutannya sama:
halaman asal yang lolos `origin_page()`, lalu panel record di
project-nya.

Bersandar pada `?project_id=` di sini tidak bertabrakan dengan larangan di
md_files/design/13-tujuan-sesudah-simpan.md §3, yang berlaku untuk
tujuan **sesudah simpan**: Batal tidak menyimpan apa pun, jadi yang
dicari halaman asal pengguna, bukan induk record yang baru tersimpan.

##### `url_project`

```python
def url_project(project_id)
```

### `class pinishi.views.PurchasingActivityCommentDeleteView`

```python
class PurchasingActivityCommentDeleteView
```

**Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.PurchasingActivityCommentUpdateView`

```python
class PurchasingActivityCommentUpdateView
```

**Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `UpdateView`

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

### `class pinishi.views.PurchasingActivityCreateView`

```python
class PurchasingActivityCreateView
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
| `get_initial` | - |

##### `form_valid`

```python
def form_valid(form)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_initial`

```python
def get_initial()
```

### `class pinishi.views.PurchasingActivityDeleteView`

```python
class PurchasingActivityDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.PurchasingActivityUpdateView`

```python
class PurchasingActivityUpdateView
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

### `class pinishi.views.PurchasingPlanCreateView`

```python
class PurchasingPlanCreateView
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
| `get_form_kwargs` | - |
| `get_initial` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

##### `get_initial`

```python
def get_initial()
```

### `class pinishi.views.PurchasingPlanDeleteView`

```python
class PurchasingPlanDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.PurchasingPlanUpdateView`

```python
class PurchasingPlanUpdateView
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
| `get_form_kwargs` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

### `class pinishi.views.ShipmentCreateView`

```python
class ShipmentCreateView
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
| `get_initial` | Batch dan nomor urutnya diisikan dari baris tempat tombolnya ditekan. |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_initial`

```python
def get_initial()
```

Batch dan nomor urutnya diisikan dari baris tempat tombolnya ditekan.

Nomornya ditebak dari yang sudah ada supaya pengisi tidak perlu
menghitung sendiri, dan tetap bisa diubah kalau tebakannya salah.

### `class pinishi.views.ShipmentDeleteView`

```python
class ShipmentDeleteView
```

**Bases:** `PulangKeProjectTerkait`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `tab_tujuan` | - | - |
| `template_name` | - | - |

### `class pinishi.views.ShipmentUpdateView`

```python
class ShipmentUpdateView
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

### `class pinishi.views.TaskRegisterCreateView`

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
| `adds_milestone` | Opened from the Milestones tab's Add button, which sends `?is_milestone=1`. |
| `get_context_data` | - |
| `get_initial` | - |
| `get_success_url` | - |
| `tab_tujuan_aktif` | - |

##### `adds_milestone`

```python
def adds_milestone()
```

Opened from the Milestones tab's Add button, which sends `?is_milestone=1`.

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_initial`

```python
def get_initial()
```

##### `get_success_url`

```python
def get_success_url()
```

##### `tab_tujuan_aktif`

```python
def tab_tujuan_aktif()
```

### `class pinishi.views.TaskRegisterDeleteView`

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

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class pinishi.views.TaskRegisterUpdateView`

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

### `pinishi.views.add_comment`

```python
def pinishi.views.add_comment(request)
```

A BoD comment on a BoD request; one on an issue has its own route, so each answers to its tab's scope.

A post that names no request is refused (400).

### `pinishi.views.add_material_document`

```python
def pinishi.views.add_material_document(request, plan_id)
```

Unggah dokumen ke satu batch material, dari drawer di tab Materials.

Pola request.FILES mentah, bukan ModelForm, mengikuti `project_mom()` di
atas: validatornya tidak jalan lewat `full_clean()` pada `.create()`, jadi
dipanggil sendiri lewat `rejected()`. Tahapnya opsional; seperti "Stage
sekarang" di form batch, nilai `BusinessProcess` mana pun diterima (lihat
`PROCUREMENT_ORIGIN_STAGES`), dan form-nya hanya menawarkan jalur batch ini.

### `pinishi.views.add_obstacle_bod_comment`

```python
def pinishi.views.add_obstacle_bod_comment(request)
```

A BoD comment on an issue: the BoD channel of its thread, shown on the issue tracker.

A post that names no issue is refused (400).

### `pinishi.views.add_obstacle_comment`

```python
def pinishi.views.add_obstacle_comment(request)
```

### `pinishi.views.add_obstacle_document`

```python
def pinishi.views.add_obstacle_document(request, pk)
```

Upload a document to one issue, from the issue's drawer in the Issues tab.

Same raw request.FILES shape as `add_material_document`: `.create()` skips
`full_clean()`, so the validator runs through `rejected()`.

### `pinishi.views.add_project_discussion_message`

```python
def pinishi.views.add_project_discussion_message(request, project_id)
```

### `pinishi.views.add_purchasing_activity_comment`

```python
def pinishi.views.add_purchasing_activity_comment(request)
```

### `pinishi.views.agent_source`

```python
def pinishi.views.agent_source(request, project_id, kind, row_id)
```

Tautan sumber di kartu laporan agent: tab, halaman, dan baris yang tepat.

Halamannya dihitung saat tautan diklik, jadi baris yang bergeser atau selesai
sesudah kartunya digambar tetap mendarat di tempat yang benar.

### `pinishi.views.ai_analysis_api`

```python
def pinishi.views.ai_analysis_api(request, project_id)
```

API endpoint to run AI analysis for a specific project.

### `pinishi.views.change_log_all_projects`

```python
def pinishi.views.change_log_all_projects(request)
```

### `pinishi.views.dashboard`

```python
def pinishi.views.dashboard(request, project_id=None)
```

### `pinishi.views.delete_document`

```python
def pinishi.views.delete_document(request, pk)
```

### `pinishi.views.delete_material_document`

```python
def pinishi.views.delete_material_document(request, pk)
```

Hapus dokumen material. Sengaja POST-only, dikonfirmasi lewat `cspConfirm`.

`tab` dikirim form supaya pengguna kembali ke tab tempat ia menekan Hapus
-- drawer Materials atau tab Documents tingkat project -- bukan selalu
mendarat di satu tab yang sama.

### `pinishi.views.delete_mom_api`

```python
def pinishi.views.delete_mom_api(request, mom_id)
```

### `pinishi.views.delete_obstacle_document`

```python
def pinishi.views.delete_obstacle_document(request, pk)
```

### `pinishi.views.delete_project_discussion_message`

```python
def pinishi.views.delete_project_discussion_message(request, pk)
```

### `pinishi.views.discussion_context`

```python
def pinishi.views.discussion_context(project, user)
```

Potongan terbaru kartu Diskusi berikut jumlah pesan yang tidak ikut.

Urutannya terbaru dulu karena CSS kartunya membalik urutan itu supaya area
gulir terbuka di pesan terbaru. Sisanya disebut jumlahnya
(md_files/design/20 §6); hitungannya cuma berangkat kalau potongannya penuh.
`.mine` marks `user`'s own messages, the side and menu of their bubble.

### `pinishi.views.discussion_done`

```python
def pinishi.views.discussion_done(request, project_id, status=204)
```

Jawaban sesudah pesan disimpan.

Permintaan `fetch` cukup diberi status; navigasi biasa dipulangkan ke kartu
Diskusi, bukan ke atas halaman (md_files/design/13).

### `pinishi.views.discussion_etag`

```python
def pinishi.views.discussion_etag(request, project_id)
```

### `pinishi.views.issue_tracker`

```python
def pinishi.views.issue_tracker(request, project_id=None)
```

### `pinishi.views.manual`

```python
def pinishi.views.manual(request)
```

The module manual, with the late and urgency rules in the words the dashboard uses.

### `pinishi.views.milestone_item_add`

```python
def pinishi.views.milestone_item_add(request, process_id)
```

### `pinishi.views.milestone_item_delete`

```python
def pinishi.views.milestone_item_delete(request, item_id)
```

### `pinishi.views.milestone_item_update`

```python
def pinishi.views.milestone_item_update(request, item_id)
```

Rename or tick one item. The whole item form is posted each time, so `done` is its current state.

### `pinishi.views.milestone_process_status`

```python
def pinishi.views.milestone_process_status(request, process_id)
```

### `pinishi.views.mom_detail_api`

```python
def pinishi.views.mom_detail_api(request, mom_id)
```

### `pinishi.views.nama_pengguna_aktif`

```python
def pinishi.views.nama_pengguna_aktif(batas=200)
```

Username untuk pemilih sebutan di kotak komentar.

Dibatasi supaya halaman tidak membawa seluruh direktori pengguna, dan
diurutkan supaya posisi sebuah nama di daftar tidak berpindah tiap muat.

### `pinishi.views.origin_page`

```python
def pinishi.views.origin_page(request, url, project_id)
```

Halaman asal pengguna kalau ia halaman pinishi milik `project_id`, selain itu None.

`url` kiriman klien (`Referer` atau field `next`), jadi disaring tiga lapis:
host sendiri lewat `url_has_allowed_host_and_scheme()` (alasannya di
ship_monitor/redirects.py), path yang resolve ke salah satu `ORIGIN_PAGES`,
dan `project_id` di path itu sama dengan project record-nya. Lapis terakhir
yang menjaga md_files/design/13-tujuan-sesudah-simpan.md §2: halaman project
lain tidak pernah muncul sesudah simpan tanpa diminta.

Alamatnya dirakit ulang lewat `reverse()`. Yang terbawa dari kiriman klien
cuma query string-nya (panel dan filter), dan query string tidak bisa
mengubah host (§5).

### `pinishi.views.own_discussion_message`

```python
def pinishi.views.own_discussion_message(request, pk)
```

Pesan milik pengguna yang login; milik orang lain dijawab 404.

Menyembunyikan tombolnya bukan kontrol akses (md_files/design/18 §11), jadi
kepemilikan diperiksa di sini, di samping izin tulis yang dijaga middleware.

### `pinishi.views.project_discussion`

```python
def pinishi.views.project_discussion(request, project_id)
```

Isi log kartu Diskusi, dibaca ulang skrip kartunya tiap beberapa detik.

`no_cache` dengan ETag: browser bertanya tiap kali, tapi selama tidak ada
yang berubah jawabannya 304 tanpa badan (md_files/design/08 §1a).

### `pinishi.views.project_mom`

```python
def pinishi.views.project_mom(request, project_id)
```

### `pinishi.views.resolve_bod_request`

```python
def pinishi.views.resolve_bod_request(request, pk)
```

### `pinishi.views.resolve_obstacle`

```python
def pinishi.views.resolve_obstacle(request, pk)
```

### `pinishi.views.save_mom_api`

```python
def pinishi.views.save_mom_api(request, project_id)
```

### `pinishi.views.sees_all_projects_history`

```python
def pinishi.views.sees_all_projects_history(user)
```

### `pinishi.views.task_no_check`

```python
def pinishi.views.task_no_check(request)
```

Cek apakah nomor task sudah dipakai pada project tujuan.

### `pinishi.views.update_project_discussion_message`

```python
def pinishi.views.update_project_discussion_message(request, pk)
```

### `pinishi.views.urgent_chunk`

```python
def pinishi.views.urgent_chunk(project, offset=0)
```

One slice of the Overview's urgent-material list, plus where the next one starts.

The whole list is scored on every call, since scores shift between requests.
ponytail: rescoring every plan per chunk; cache the scored list if chunks get slow.

### `pinishi.views.urgent_materials_chunk`

```python
def pinishi.views.urgent_materials_chunk(request, project_id)
```

Next items for the urgent-material list's infinite scroll on the Overview.

# ai_core

## `ai_core.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AiReportBase` | Abstract base for per-app AI report models. |
| `AiReportIndex` | Denormalized, cross-app read-model for AI agent activity. |
| `LlmProbe` | Satu baris per pemeriksaan kesehatan VM-LLM. |

### `class ai_core.models.AiReportBase`

```python
class AiReportBase
```

**Bases:** `models.Model`

Abstract base for per-app AI report models.

Deliberately **abstract** (not a concrete model) so that an app's own
report model (e.g. `localization.ProjectAiReport`) subclassing this does
NOT trigger Django multi-table inheritance. Abstract inheritance copies
these fields into the child's own table as if they'd been pasted in by
hand -- no hidden parent table, no OneToOne PK, no migration surprise for
apps that already have a report table (see
AI_AGENT_TARGET_ARCHITECTURE.md §5a for the full reasoning).

New apps (marketing, pinishi, account_payable, risk_engine, ...) should
subclass this directly for their own concrete `*AiReport` model instead
of redefining these fields.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `model_name` | - | - |
| `payload` | - | - |
| `provider` | - | - |
| `status_summary` | - | - |

### `class ai_core.models.AiReportIndex`

```python
class AiReportIndex
```

**Bases:** `models.Model`

Denormalized, cross-app read-model for AI agent activity.

Written automatically by `BaseAppAiAgent.run()` alongside every report
created through the shared agent base, so a future cross-app dashboard
("all AI activity this week across every app") can query one table
instead of UNION-ing every app's own report table.

`report_id` is intentionally NOT a real ForeignKey -- the target model
differs per app (localization.ProjectAiReport, risk_engine.RiskAiReport,
...), so a GenericForeignKey would be the only FK-based alternative, at
the cost of DB-level cascade/integrity guarantees. This index is a
read-model, not the source of truth, so that trade-off doesn't apply
here (full discussion in AI_AGENT_TARGET_ARCHITECTURE.md §1c).

One row per report: (app_label, report_type, report_id) is unique, so
indexing the same report again updates its row instead of counting the
report twice. That holds as long as one (app_label, report_type) pair is
written by one agent with one report table; `AGENT_REGISTRY` is keyed by
app_label, which keeps it so today.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `app_label` | - | - |
| `created_at` | - | - |
| `model_name` | - | - |
| `provider` | - | - |
| `report_id` | - | - |
| `report_type` | - | - |
| `status_summary` | - | - |
| `target_repr` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `drop_rows_of_deleted_reports` | Delete the rows of `agent` whose report is gone, and return how many. |

##### `drop_rows_of_deleted_reports`

```python
def drop_rows_of_deleted_reports(agent)
```

Delete the rows of `agent` whose report is gone, and return how many.

A deleted report (its project deleted, say) left its row behind, and
the scheduled run then took that row for "already analysed today".
Without `agent.report_model` nothing can be checked, so nothing goes.

### `class ai_core.models.LlmProbe`

```python
class LlmProbe
```

**Bases:** `models.Model`

Satu baris per pemeriksaan kesehatan VM-LLM.

Ada karena batch terjadwal jalan tanpa orang di depan layar. Tanpa riwayat,
mesin model yang mati pukul 18.00 menghasilkan kegagalan senyap: laporannya
tidak terbit, tidak ada yang mengadu, dan baru ketahuan besok pagi. Tabel ini
yang membuat pertanyaan "mati sejak jam berapa" punya jawaban.

Kolomnya dicocokkan satu-satu dengan kembalian `vmllm.hidup()`, jadi
penyimpanannya meneruskan dict itu tanpa penerjemahan. Kalau bentuk di sana
berubah, yang di sini ikut -- dan itu disengaja: dua bentuk yang boleh
berbeda adalah dua bentuk yang akan berbeda.

**Periode gangguan sengaja BUKAN tabel sendiri.** "Mati dari jam X sampai Y"
diturunkan dari deretan `ok=False` yang berurutan lewat `rentang_mati()`.
Tabel yang menyimpan buka-tutup butuh logika buka-tutup, dan logika buka-tutup
yang bocor sekali akan bohong selamanya tanpa ada yang sadar -- sementara
deretan baris apa adanya tidak bisa bohong tentang apa pun selain dirinya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `JADWAL` | - | - |
| `PANTAU` | - | - |
| `SUMBER` | - | - |
| `checked_at` | - | - |
| `jenis` | - | - |
| `lama_ms` | - | - |
| `model_name` | - | - |
| `ok` | - | - |
| `sebab` | - | - |
| `source` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `dari_catatan` | Simpan kembalian `vmllm.hidup()` apa adanya. |
| `rentang_mati` | Periode gangguan, diturunkan dari deretan baris `ok=False`. |

##### `dari_catatan`

```python
def dari_catatan(catatan, source=PANTAU)
```

Simpan kembalian `vmllm.hidup()` apa adanya.

##### `rentang_mati`

```python
def rentang_mati(batas=20)
```

Periode gangguan, diturunkan dari deretan baris `ok=False`.

Kembaliannya daftar dict `{mulai, selesai, jumlah, jenis}`, terbaru
dulu. `selesai=None` berarti gangguannya masih berlangsung.

Dihitung di Python, bukan SQL: jumlah barisnya kecil (satu per
pemeriksaan) dan window function untuk mengelompokkan deretan berurutan
jauh lebih sulit dibaca daripada satu putaran biasa.

## `ai_core.services`

### `ai_core.services.telegram_service`

Telegram notification helpers, shared across every app's AI agent.

Moved from `localization/services/telegram_service.py` -- the implementation
was already app-agnostic (it reads `report.project`, `report.warnings_data`,
`report.created_at` via plain attribute access, and `project.telegram_chat_id`
via `getattr()` with a fallback to `settings.TELEGRAM_CHAT_ID`), so no
behavior change was needed to make it reusable. Any app's `signals.py` can
import from here instead of reaching into `localization`.

#### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `format_risk_summary` | Reads report.warnings_data, maps type to sort weight, sorts descending, |
| `format_supervisor_summary` | Formats SupervisorReport into Telegram messages. |
| `resolve_chat_id` | Returns project.telegram_chat_id if set, otherwise settings.TELEGRAM_CHAT_ID. |
| `send_custom_telegram_message` | - |
| `send_raw_telegram_api` | - |
| `send_telegram_message` | Sends a single Telegram message to the specified chat ID. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `logger` | - | - |

#### `ai_core.services.telegram_service.format_risk_summary`

```python
def ai_core.services.telegram_service.format_risk_summary(report) -> List[str]
```

Reads report.warnings_data, maps type to sort weight, sorts descending,
and builds HTML-formatted messages. Splits into multiple messages if exceeds 4096 chars.

#### `ai_core.services.telegram_service.format_supervisor_summary`

```python
def ai_core.services.telegram_service.format_supervisor_summary(report) -> List[str]
```

Formats SupervisorReport into Telegram messages.

#### `ai_core.services.telegram_service.resolve_chat_id`

```python
def ai_core.services.telegram_service.resolve_chat_id(project) -> str
```

Returns project.telegram_chat_id if set, otherwise settings.TELEGRAM_CHAT_ID.

#### `ai_core.services.telegram_service.send_custom_telegram_message`

```python
def ai_core.services.telegram_service.send_custom_telegram_message(chat_id, text)
```

#### `ai_core.services.telegram_service.send_raw_telegram_api`

```python
def ai_core.services.telegram_service.send_raw_telegram_api(method, payload)
```

#### `ai_core.services.telegram_service.send_telegram_message`

```python
def ai_core.services.telegram_service.send_telegram_message(chat_id: str, text: str) -> Optional[requests.Response]
```

Sends a single Telegram message to the specified chat ID.

Every AI-report model's post_save signal calls this synchronously
(account_payable, localization, marketing, pinishi), so any
`manage.py test` run that saves one of those models would otherwise block
~30s per save waiting on a real `requests.post()`. No-op during tests
(see ship_monitor.testconfig.running_tests), regardless of whether a
token happens to be configured.

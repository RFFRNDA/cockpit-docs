# agile.taskreport.services

What the Reporting Task pages and the AI agent read: one list of finished and open work from Scrum and Kanban.

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.taskreport.services`

## Remarks

Only reads Scrum and Kanban tables. The rule for "finished" and every sum lives here so a page and the agent cannot
disagree. An intern is a person a Kanban project lists as an assignee and no project lists as a reporter; everyone else
is an employee, so a project with no assignee list has none.

## Classes

| Class | Description |
| :--- | :--- |
| [WorkRecord](classes/WorkRecord/index.md) | Dataclass frozen yang menyatukan representasi satu item pekerjaan dari Scrum maupun Kanban untuk perhitungan laporan. |

## Functions

| Function | Description |
| :--- | :--- |
| [bug_summary](functions/bug_summary.md) | Open bugs by level and source, by age bucket, and bugs opened against closed per week (last 8 weeks). |
| [clean_group](functions/clean_group.md) | Menormalisasi parameter group agar tetap valid dalam GROUPS dengan bawaan EVERYONE. |
| [clean_source](functions/clean_source.md) | Menormalisasi parameter source agar tetap valid dalam SOURCES dengan bawaan KANBAN. |
| [evidence_posts](functions/evidence_posts.md) | Posts of evidence over the period, as bars: [{'label', 'interns', 'others'}], the others being whoever replies. |
| [finished_by_kind](functions/finished_by_kind.md) | How many of each kind (story, task, bug) were finished in the period. |
| [group_figures](functions/group_figures.md) | Finished in the period and open now for each group, read from the work itself so that work with no person is in the employees' figures as it is in the totals: {EMPLOYEES: {'finished', 'open'}, INTERNS: {...}}. |
| [help_requests](functions/help_requests.md) | The posts that tagged a mentor in the period: how many still wait for an answer and how many no longer do (answered, or the card is done). |
| [in_group](functions/in_group.md) | The records of `group`: the interns' or everyone else's (work with no person counts with the employees). |
| [intern_ids](functions/intern_ids.md) | The people the Kanban projects list as assignees and no project lists as reporters. |
| [is_intern](functions/is_intern.md) | Whether `person_id` is one of `interns`; work with no person is nobody's, so it counts with the employees. |
| [kanban_records](functions/kanban_records.md) | Mengambil seluruh Issue Kanban beserta waktu selesainya dari CardEvent atau updated_at menjadi daftar WorkRecord. |
| [open_by_age](functions/open_by_age.md) | How many open items are in each age bucket of `BUG_AGE_BUCKETS`. |
| [person_rows](functions/person_rows.md) | One row per person with work finished in the period or still open, ordered by name. |
| [records](functions/records.md) | Menggabungkan daftar WorkRecord dari sumber Scrum, Kanban, atau keduanya sesuai parameter source. |
| [resolve_period](functions/resolve_period.md) | (start, end, preset) from request params; a bad or reversed date falls back to the last two weeks. |
| [scrum_records](functions/scrum_records.md) | Mengambil seluruh UserStory, Task, dan Bug Scrum beserta waktu selesainya dari LogEntry atau updated_at menjadi daftar WorkRecord. |
| [shows](functions/shows.md) | Whether the pages draw the employees (`which` EMPLOYEES) or the interns (INTERNS) when `group` is asked for. |
| [throughput](functions/throughput.md) | Finished work over the period, as bars: [{'label', 'employees', 'interns', 'estimated'}]. |
| [totals](functions/totals.md) | Menghitung total item selesai dalam periode, item masih terbuka, dan bug terbuka dari daftar WorkRecord. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BUG_AGE_BUCKETS](attributes/BUG_AGE_BUCKETS.md) | Tuple rentang usia item terbuka dalam hari yaitu 0-7 days, 8-30 days, dan 31+ days. |
| [BUG_TREND_WEEKS](attributes/BUG_TREND_WEEKS.md) | Jumlah minggu terakhir (8) yang dihitung untuk grafik tren pembukaan dan penutupan bug. |
| [DAILY_BARS_UP_TO_DAYS](attributes/DAILY_BARS_UP_TO_DAYS.md) | Batas jumlah hari (31) sebelum pengelompokan grafik beralih dari harian ke mingguan. |
| [DEFAULT_DAYS](attributes/DEFAULT_DAYS.md) | Rentang hari bawaan (14) ketika parameter periode laporan tidak ditentukan atau tidak valid. |
| [GROUPS](attributes/GROUPS.md) | Tuple nilai filter kelompok pengguna yang valid yaitu both, employees, dan interns. |
| [MAX_DAYS](attributes/MAX_DAYS.md) | Batas maksimal rentang hari periode laporan yang diizinkan yaitu 366 hari. |
| [SOURCES](attributes/SOURCES.md) | Tuple sumber data laporan yang valid yaitu kanban, scrum, dan all. |

# Functions (agile.taskreport.services)

| Function | Description |
| :--- | :--- |
| [bug_summary](bug_summary.md) | Open bugs by level and source, by age bucket, and bugs opened against closed per week (last 8 weeks). |
| [clean_group](clean_group.md) | Menormalisasi parameter group agar tetap valid dalam GROUPS dengan bawaan EVERYONE. |
| [clean_source](clean_source.md) | Menormalisasi parameter source agar tetap valid dalam SOURCES dengan bawaan KANBAN. |
| [evidence_posts](evidence_posts.md) | Posts of evidence over the period, as bars: [{'label', 'interns', 'others'}], the others being whoever replies. |
| [finished_by_kind](finished_by_kind.md) | How many of each kind (story, task, bug) were finished in the period. |
| [group_figures](group_figures.md) | Finished in the period and open now for each group, read from the work itself so that work with no person is in the employees' figures as it is in the totals: {EMPLOYEES: {'finished', 'open'}, INTERNS: {...}}. |
| [help_requests](help_requests.md) | The posts that tagged a mentor in the period: how many still wait for an answer and how many no longer do (answered, or the card is done). |
| [in_group](in_group.md) | The records of `group`: the interns' or everyone else's (work with no person counts with the employees). |
| [intern_ids](intern_ids.md) | The people the Kanban projects list as assignees and no project lists as reporters. |
| [is_intern](is_intern.md) | Whether `person_id` is one of `interns`; work with no person is nobody's, so it counts with the employees. |
| [kanban_records](kanban_records.md) | Mengambil seluruh Issue Kanban beserta waktu selesainya dari CardEvent atau updated_at menjadi daftar WorkRecord. |
| [open_by_age](open_by_age.md) | How many open items are in each age bucket of `BUG_AGE_BUCKETS`. |
| [person_rows](person_rows.md) | One row per person with work finished in the period or still open, ordered by name. |
| [records](records.md) | Menggabungkan daftar WorkRecord dari sumber Scrum, Kanban, atau keduanya sesuai parameter source. |
| [resolve_period](resolve_period.md) | (start, end, preset) from request params; a bad or reversed date falls back to the last two weeks. |
| [scrum_records](scrum_records.md) | Mengambil seluruh UserStory, Task, dan Bug Scrum beserta waktu selesainya dari LogEntry atau updated_at menjadi daftar WorkRecord. |
| [shows](shows.md) | Whether the pages draw the employees (`which` EMPLOYEES) or the interns (INTERNS) when `group` is asked for. |
| [throughput](throughput.md) | Finished work over the period, as bars: [{'label', 'employees', 'interns', 'estimated'}]. |
| [totals](totals.md) | Menghitung total item selesai dalam periode, item masih terbuka, dan bug terbuka dari daftar WorkRecord. |

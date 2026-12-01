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
| [WorkRecord](classes/WorkRecord/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [bug_summary](functions/bug_summary.md) | Open bugs by level and source, by age bucket, and bugs opened against closed per week (last 8 weeks). |
| [clean_group](functions/clean_group.md) | - |
| [clean_source](functions/clean_source.md) | - |
| [evidence_posts](functions/evidence_posts.md) | Posts of evidence over the period, as bars: [{'label', 'interns', 'others'}], the others being whoever replies. |
| [finished_by_kind](functions/finished_by_kind.md) | How many of each kind (story, task, bug) were finished in the period. |
| [group_figures](functions/group_figures.md) | Finished in the period and open now for each group, read from the work itself so that work with no person is in the employees' figures as it is in the totals: {EMPLOYEES: {'finished', 'open'}, INTERNS: {...}}. |
| [help_requests](functions/help_requests.md) | The posts that tagged a mentor in the period: how many still wait for an answer and how many no longer do (answered, or the card is done). |
| [in_group](functions/in_group.md) | The records of `group`: the interns' or everyone else's (work with no person counts with the employees). |
| [intern_ids](functions/intern_ids.md) | The people the Kanban projects list as assignees and no project lists as reporters. |
| [is_intern](functions/is_intern.md) | Whether `person_id` is one of `interns`; work with no person is nobody's, so it counts with the employees. |
| [kanban_records](functions/kanban_records.md) | - |
| [open_by_age](functions/open_by_age.md) | How many open items are in each age bucket of `BUG_AGE_BUCKETS`. |
| [person_rows](functions/person_rows.md) | One row per person with work finished in the period or still open, ordered by name. |
| [records](functions/records.md) | - |
| [resolve_period](functions/resolve_period.md) | (start, end, preset) from request params; a bad or reversed date falls back to the last two weeks. |
| [scrum_records](functions/scrum_records.md) | - |
| [shows](functions/shows.md) | Whether the pages draw the employees (`which` EMPLOYEES) or the interns (INTERNS) when `group` is asked for. |
| [throughput](functions/throughput.md) | Finished work over the period, as bars: [{'label', 'employees', 'interns', 'estimated'}]. |
| [totals](functions/totals.md) | - |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BUG_AGE_BUCKETS](attributes/BUG_AGE_BUCKETS.md) | - |
| [BUG_TREND_WEEKS](attributes/BUG_TREND_WEEKS.md) | - |
| [DAILY_BARS_UP_TO_DAYS](attributes/DAILY_BARS_UP_TO_DAYS.md) | - |
| [DEFAULT_DAYS](attributes/DEFAULT_DAYS.md) | - |
| [GROUPS](attributes/GROUPS.md) | - |
| [MAX_DAYS](attributes/MAX_DAYS.md) | - |
| [SOURCES](attributes/SOURCES.md) | - |

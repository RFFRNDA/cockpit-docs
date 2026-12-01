# Methods (AnswerDeadline)

| Method | Description |
| :--- | :--- |
| [due_for](due_for.md) | `(due_at, rule)` for a column held by `role_ids` of a proposal submitted at `submitted_at`: the earliest of the moments the roles are due, and the row of `rules` that gave it. `(None, None)` when no rule covers it. |
| [rules](rules.md) | `{role pk or None: [DeadlineRule]}`, oldest first. |

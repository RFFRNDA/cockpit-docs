# AnswerDeadline

When the column of a role in the approval matrix must have answered: `days` whole days after the day the proposal was submitted, at `cutoff`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class AnswerDeadline
```

## Remarks

A row with a `role` is that role's rule; a row without one is the rule of every role that has none of its own in
force. From `starts_on` until the next row of the same `role` starts, a proposal submitted in that stretch is due by
this row; the proposals already in the matrix when a row starts keep the rule they were submitted under, but a row that
is changed or deleted changes the deadline of every proposal that was submitted under it. A role
with no row in force and no row without a role, and a day before the first row, have no deadline and nobody is late.
A person who holds several roles is due at the earliest of theirs. This is the one place that says what late means:
the deadline table, the glow in the matrix and the notices all read `due_for`. Times are read in the local zone.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cutoff](attributes/cutoff.md) | Jam batas waktu pada hari jatuh tempo setelahnya kolom approval yang belum dijawab dianggap terlambat. |
| [days](attributes/days.md) | Jumlah hari penuh setelah tanggal pengajuan proposal hingga hari jatuh tempo pemberian jawaban. |
| [role](attributes/role.md) | Relasi opsional ke `custom_auth.Role` pemilik aturan tenggat ini, atau null sebagai aturan bawaan bagi role tanpa aturan khusus. |
| [starts_on](attributes/starts_on.md) | Tanggal mulai berlakunya aturan tenggat jawaban bagi proposal yang diajukan pada atau setelah hari tersebut. |

## Methods

| Method | Description |
| :--- | :--- |
| [due_for](methods/due_for.md) | `(due_at, rule)` for a column held by `role_ids` of a proposal submitted at `submitted_at`: the earliest of the moments the roles are due, and the row of `rules` that gave it. `(None, None)` when no rule covers it. |
| [rules](methods/rules.md) | `{role pk or None: [DeadlineRule]}`, oldest first. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `AnswerDeadline` yang memaksa keunikan kombinasi `role` dan `starts_on` termasuk saat `role` kosong. |

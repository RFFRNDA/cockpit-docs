# Methods (OpeningBalance)

| Method | Description |
| :--- | :--- |
| [audit_text](audit_text.md) | `rows` as the audit log keeps them: source, amount, day and id of each, so the row can be found again. |
| [by_day](by_day.md) | `{date: [rows, newest first]}` for the dates from `first` to `last`, both included. |
| [clean](clean.md) | Memvalidasi bahwa `expiry_date` tidak mendahului `date` dan melempar `ValidationError` jika melanggar. |
| [idr_on](idr_on.md) | This amount in IDR at the rate of `day`; None when its currency has no rate at all. |
| [on](on.md) | The balances written for `day`: the newest row of each position, or an empty list. |
| [position_of](position_of.md) | What a later row replaces: the same source in the same currency. No source is a position of its own. |
| [rate_on](rate_on.md) | ``(rate, the date that rate is of)`` that `idr_on` prices this amount with; None for rupiah or without a rate. |
| [standing_by_day](standing_by_day.md) | `{day: balances standing on it}` for each day from `first` to `last`; a day nothing stands on maps to []. |
| [standing_on](standing_on.md) | The balances that stand for `day`, IDR first: see `standing_by_day`. |
| [standing_on_written_days](standing_on_written_days.md) | `[(day, balances standing on it)]` for each day something was written, newest first. |
| [stands_in_on](stands_in_on.md) | Does this row stand in for `day` without being its own, that is, is it carried from the day it was written? |
| [summary](summary.md) | `rows` as a reader says them in one line, each with the source that holds it: `Rp 5.000.000 Kas BNI, USD 1.000`. |
| [total_idr](total_idr.md) | The IDR the `rows` come to at the rates of `day`; None without rows, or when one has no rate. |
| [used_by](used_by.md) | What points at this row with `PROTECT`: the owners, for a row that only joins an owner to it (`OWNER`). |
| [used_by_many](used_by_many.md) | `{row.pk: what points at that row}`: one read per protecting relation, however many rows. |
| [written_after](written_after.md) | The newest row of each position, of those dated on or before `day` and written after the row `pk`. |

# Functions (account_payable.services.facility_usage_check)

| Function | Description |
| :--- | :--- |
| [attach](attach.md) | `documents` (which come with what `check` reads) as a list, each given its `findings`: the one way every reader of the recap finds what is odd about them. |
| [check](check.md) | `{document pk: tuple of Finding}` for `documents`, which come with `instrument`, `vendor`, `project` and `stages` read. A few queries however many documents there are: the LC/SKBDN register read once, and the debits counted per AP. |
| [reading](reading.md) | `documents` (a queryset of `FacilityUsageDocument`) with what `check` reads, what every reader asks for at least. |

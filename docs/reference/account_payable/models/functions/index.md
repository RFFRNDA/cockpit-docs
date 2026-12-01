# Functions (account_payable.models)

| Function | Description |
| :--- | :--- |
| [aging_start_sql](aging_start_sql.md) | The SQL twin of `APEntry.aging_start`: an expression for the day an AP's age counts from. |
| [ranking_order](ranking_order.md) | The terms the AP list is put in order by, the heaviest first, on the aliases `APEntryQuerySet.ranked` makes. The one place the order is written: `ranked` orders by it and `list_figures` numbers the rows of the list by it. |
| [rule_in_force](rule_in_force.md) | The row of `rows` (tuples whose first item is the day the rule starts, oldest first) that holds on `day`, None before the first. |
| [weight_tier](weight_tier.md) | 'low', 'medium' or 'high' for an `APEntry.weight`; None for an AP without one. |

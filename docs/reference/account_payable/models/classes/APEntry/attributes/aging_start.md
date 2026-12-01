# aging_start

The day this AP's age counts from, or None: by the `AgingRule` of the day it was received.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

The one rule every reader of age goes through: `age_days` here, `aging_start_sql` in SQL. A reader that needs
the day an AP is priced at reads `treasury_received_date` instead, which no rule moves. An AP whose rule
names a field ERP left empty (no voucher date) keeps the received day.

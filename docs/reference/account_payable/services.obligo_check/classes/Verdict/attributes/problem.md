# problem

What the payments say is odd about the line, the one rule for every reader: `MISSING` when no payment carries its BTD, `OTHER_VENDOR` when some do and none is its vendor's, else None. A line with no vendor has none to compare, so it is only ever missing.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.services.obligo_check`
- **Class:** `Verdict`

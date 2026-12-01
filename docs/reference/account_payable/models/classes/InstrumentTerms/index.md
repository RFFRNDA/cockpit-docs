# InstrumentTerms

What the bank holds against an LC or SKBDN it has opened: the cash blocked as collateral, the day it expires and its status, as Treasury types them.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class InstrumentTerms
```

## Remarks

One row per AP, and the row is what says the bank opened the document (`APEntryQuerySet.opened`): an LC or SKBDN
without one is still outstanding. The three may all be empty. They sit beside the AP because a payable settled by
TT has none of them. `collateral` is in the AP's currency (the unit of `APEntry.amount`): cash of the company that
the bank blocks, not a loan, so nothing here subtracts it from a limit or a balance. Which facility pays the
document is `PaymentMethod`, chosen before the bank opens it.

DEBT: nothing writes this row from ERP yet, though the opening and the blocking are payments there. A marker table
in the pattern of `InstallmentSource`, filled by the sync from those payments, removes it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ap_entry](attributes/ap_entry.md) | - |
| [collateral](attributes/collateral.md) | - |
| [expiry_date](attributes/expiry_date.md) | - |
| [status](attributes/status.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [audit_facts](methods/audit_facts.md) | What the log keeps of the terms of `entry`, as `{field: text}`: `opened` is 'yes' once the row exists, and a term not given is empty text. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

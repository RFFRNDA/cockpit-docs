# GLEntry

One line of the ledger export. The export carries no line id, so an upload replaces the whole table.

## Definition

- **Type:** Class
- **Namespace:** `gl_analytics.models`
- **Bases:** `models.Model`

```python
class GLEntry
```

## Remarks

The export's combined columns are not kept beside their parts: `Project/Code` and `Cost Center/Code` give
their code to `project_code` and `cost_center_code` at upload, and `balance` is debit less credit, read
from the two (dropped as stored columns in migration 0005).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [account](attributes/account.md) | - |
| [account_code](attributes/account_code.md) | - |
| [amount_in_currency](attributes/amount_in_currency.md) | - |
| [analytic_account](attributes/analytic_account.md) | - |
| [cost_center](attributes/cost_center.md) | - |
| [cost_center_code](attributes/cost_center_code.md) | - |
| [credit](attributes/credit.md) | - |
| [currency](attributes/currency.md) | - |
| [currency_rate](attributes/currency_rate.md) | - |
| [date](attributes/date.md) | - |
| [debit](attributes/debit.md) | - |
| [fa_object_asset_name](attributes/fa_object_asset_name.md) | - |
| [fa_object_code](attributes/fa_object_code.md) | - |
| [fund_code](attributes/fund_code.md) | - |
| [id_number](attributes/id_number.md) | - |
| [journal](attributes/journal.md) | - |
| [journal_entry](attributes/journal_entry.md) | - |
| [label](attributes/label.md) | - |
| [number_payment](attributes/number_payment.md) | - |
| [objects](attributes/objects.md) | - |
| [partner](attributes/partner.md) | - |
| [project](attributes/project.md) | - |
| [project_code](attributes/project_code.md) | - |
| [quantity](attributes/quantity.md) | - |
| [reference](attributes/reference.md) | - |
| [status](attributes/status.md) | - |
| [voucher_text](attributes/voucher_text.md) | - |
| [voucher_type](attributes/voucher_type.md) | - |
| [wbs](attributes/wbs.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [balance](methods/balance.md) | Debit less credit, what ERP's `account_move_line.balance` is, for one row read without `with_balance`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

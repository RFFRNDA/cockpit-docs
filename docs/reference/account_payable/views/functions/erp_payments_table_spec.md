# erp_payments_table_spec

The ERP payments of one AP as a table; `summary` is `APEntry.erp_payment_summary()` of that AP.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def erp_payments_table_spec(summary, may_link=False)
```

## Remarks

`may_link` adds the Actions column that ties a payment to an installment, for treasury only; everyone else reads
the same six columns. A payment that pays an installment is let go from the installment's own row in the AP
window, so there is no control for that here.

Newest first, undated last, until an order is chosen in the Sort by menu or a head is pressed: the Date head once
for oldest first, twice for newest first, three times for the table's own order again. The state chips offer only the states this AP has (02 §3),
each with its count, so a state ERP sent that this module does not know is
still one click away.

The Amount column has no total: the rows can hold payments in a dead state (`DEAD_STATES`) beside the live ones,
and a sum over them would add both.

The date, voucher and amount columns take no filter of their own: the box
for the payment or voucher number is on the first column, and a date range
was not asked for.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `summary` | - | - |
| `may_link` | - | `False` |

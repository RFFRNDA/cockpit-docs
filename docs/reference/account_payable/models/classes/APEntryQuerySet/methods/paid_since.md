# paid_since

Paid APs whose money moved at or after the moment `since`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def paid_since(since)
```

## Remarks

An AP paid through ERP counts by the last change ERP made to one of its
payments (`erp_changed_at`), not by the day the payment turned posted
(`ErpPayment.posted_on`, which ERP keeps only in its status log): one
touched later, at a reconciliation say, falls in the window too, and
one ERP never stamped falls in none. An AP paid outside ERP counts by
the day treasury recorded it paid (`ManualPayment.paid_on`). It answers "when did the money move", which is not
"when did the payment turn posted" (`posted_on`): a payment touched later still moves it, and the payments the log
has no posting for (`posted_on` empty) would fall out of the window.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `since` | - | - |

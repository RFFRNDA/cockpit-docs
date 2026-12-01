# keeper_of

The AP that keeps an LC/SKBDN document which `entries`, APs of one vendor, hold twice; None when a person chooses.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def keeper_of(entries)
```

## Remarks

The only one added here (`is_imported`) wins, since the document sets its amount and vendor; two added here are for
a person. With none added here the one a person made something on (the bank's terms, a way of paying) wins, then
the AP holding the oldest ERP payment, the lowest pk on a tie, as the sync files a new payment under the AP of
an older one (`APEntryLoader._place_termins`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entries` | - | - |

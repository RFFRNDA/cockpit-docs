# record_review

`by`, Treasury, checks this vendor: notes it, opens `findings`, closes the open anomalies `close`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `Vendor`

```python
def record_review(by, note='', findings=(), close=())
```

## Remarks

A review with neither is the vendor checked and found in order, so it is
refused while an anomaly is still open: the history would say "nothing
found" beside one. Closing needs a note, the follow-up that closed it.
The lock keeps two reviews from closing one anomaly twice.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `note` | - | `''` |
| `findings` | - | `()` |
| `close` | - | `()` |

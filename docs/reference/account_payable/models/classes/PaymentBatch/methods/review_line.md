# review_line

`by` approves or rejects one line of the proposal under review, in her own column; the remark is optional.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def review_line(line, by, approved, remark=None)
```

## Remarks

Whoever has a column in the review decides (`review_columns`), the reviewer included. Approving a line ERP
paid or cancelled is refused as `decide` does. Returns the `LineDecision`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `line` | - | - |
| `by` | - | - |
| `approved` | - | - |
| `remark` | - | `None` |

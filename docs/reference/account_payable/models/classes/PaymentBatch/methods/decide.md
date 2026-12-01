# decide

`by`, who sits in the matrix, approves or rejects one line; the remark is optional.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def decide(line, by, approved, remark=None)
```

## Remarks

A review column (`review_stage_ids`) answers in the review stage, and its holder may change those cells until the finalize.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `line` | - | - |
| `by` | - | - |
| `approved` | - | - |
| `remark` | - | `None` |

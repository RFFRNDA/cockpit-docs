# set_line_remark

Replace the remark on `line` ('' for none), trimmed; refused above `PaymentBatchLine.REMARK_LENGTH`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def set_line_remark(by, line, remark)
```

## Remarks

Only a draft: one under review is locked for staff. A draft returned from review keeps the answers given
(`return_to_draft`), so the people who watch the draft are told its lines changed and read the remark again.
Whoever may change the lines of a draft writes it, as with `remove_lines`: a draft is shared work, and a
line from before `added_by` was recorded has no one else. One audit log row says who changed it and from
what, as `set_note` does.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `line` | - | - |
| `remark` | - | - |

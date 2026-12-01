# discard_confirm_text

The question the Discard button asks before it deletes a proposal named `label` (`PaymentBatch.label`), which holds `line_count` lines.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def discard_confirm_text(label, status, line_count)
```

## Remarks

A draft holds no decision. Any other stage is deleted by whoever holds the Delete level of `PROPOSALS`, with the decisions made on its
lines. Either way the question says how many lines go.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `label` | - | - |
| `status` | - | - |
| `line_count` | - | - |

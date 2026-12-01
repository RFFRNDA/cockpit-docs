# set_note

Replace the title of this proposal, trimmed and cut at `NOTE_LENGTH`; '' goes back to `default_title` (`title`).

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def set_note(by, note)
```

## Remarks

At any stage: the title is a label that the PDF of the approval matrix and the monitoring feed read as it
stands, and no decision rests on it. One audit log row says who changed it and from what, as`choose_opening_balance` does.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `note` | - | - |

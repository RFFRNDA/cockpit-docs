# create_draft

A new, empty draft made by `by`; any number of drafts may be open at once.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchQuerySet`

```python
def create_draft(by, note='')
```

## Remarks

Its title is `note` as the person wrote it; left empty, it starts as `default_title` and is theirs to edit
(`set_note`), so the page, the list and the PDF show what is stored (`PaymentBatch.title`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `note` | - | `''` |

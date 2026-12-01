# agent_source

A row the AP Agent cites, on the page that shows it now, with the row as the fragment.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def agent_source(request, kind, row_id)
```

## Remarks

Worked out when the link is clicked, not when the report was written: by
then an AP may have moved pages in the ranked list, or left it. An open AP
lands on its page of the list; one no longer open, and every installment or
ERP payment, lands on the AP's own page. A submitted batch lands on the batch
list. The fragment is the row's id, which the page highlights.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `kind` | - | - |
| `row_id` | - | - |

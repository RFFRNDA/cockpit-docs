# project_flow_received

The receipts behind one Received cell, for the popover that opens on it.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def project_flow_received(request)
```

## Remarks

``project`` is a project id, or ``unknown`` for the receipts that name no project: the head
without one. The period is the card's (`_ProjectFlowSelection`), and only actual entries
count. Answers ``{"text", "lines"}``: the three largest receipts in rupiah, then one line
for the rest, so everything listed adds up to the cell.

Fetched when the popover opens and not rendered with the card, because the card would carry
one list per project and most are never opened.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

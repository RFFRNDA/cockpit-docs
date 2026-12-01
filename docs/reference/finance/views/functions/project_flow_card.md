# project_flow_card

The project flow's card, fetched by the page once it is open.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def project_flow_card(request)
```

## Remarks

Lazy for the reason the pivot's is: the aggregate reads the whole ledger, and
a page that computes it before `render` has nowhere to say it is working.
Called again each time the scope control is pressed, which swaps this card.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

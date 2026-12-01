# cash_flow

One tab of the Cash Flow page.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def cash_flow(request, tab=CASH_FLOW_DEFAULT_TAB)
```

## Remarks

The tab not being viewed is not rendered at all: only one tab's content is
ever on the page.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `tab` | - | `CASH_FLOW_DEFAULT_TAB` |

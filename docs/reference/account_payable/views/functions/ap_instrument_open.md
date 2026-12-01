# ap_instrument_open

The holder of the Edit level of `rbac.LC` records that the bank opened an LC or SKBDN, with what it holds against it.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_instrument_open(request, pk)
```

## Remarks

The same window changes the terms of one already opened. All three may stay empty: saving is what says it is opened,
so the document leaves the outstanding list. A save returns to the page the window was opened on
(`_page_opened_from`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

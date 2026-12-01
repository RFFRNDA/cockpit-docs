# ap_entry_panel

One AP in a modal: its facts and installments. Treasury edits the installments still free to change.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_entry_panel(request, pk)
```

## Remarks

A save that fails is answered with the same panel holding what was typed
and the reasons; nothing has been written by then. `?readonly` shows treasury
the panel as everyone else sees it, for pages that only look at an AP.
The ERP payments an installment holds are written under it. The others are
not in this answer: they arrive as their own lazy fragment
(`ap_erp_payments`), a page at a time.

A POST with an `action` is one of treasury's moves between ERP payments and
installments (`_panel_action`); the panel comes back drawn again with what
it did as the toast text.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

# ap_entry_edit

The holder of the Edit level of `rbac.LC` changes a payable that was added here (an LC, SKBDN, ...): the Add AP form, filled in with what it holds.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_entry_edit(request, pk)
```

## Remarks

Only an open AP made by the form or the import (`is_imported`) opens: ERP decides every other. A save returns to the
page the window was opened on, filter and page included: the page is read from the Referer of the opening click
and rides in the form as `next`, since the Referer of the save is this page itself. Its installments are edited in
the AP window; the due date field is here only while the AP has the single installment that the date moves
(`free_installment`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

# ap_entry_delete

The holder of the Delete level of `rbac.LC` deletes a payable that was added here, with its installments.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_entry_delete(request, pk)
```

## Remarks

The refusal reads as the AP window draws it (`APEntry.deletion_refusal`), and comes back as a message on the page
the button was pressed on. The form posts the `token` of what its dialog listed; a delete that finds something else
there does nothing and says so.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

# ap_entry_apply_ties

Treasury confirms the ties the AP's page suggested, with one button, and comes back to that page.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_entry_apply_ties(request, pk)
```

## Remarks

The pairs are worked out again here (`APEntry.suggest_ties`); what the browser sends is only the digest of
the ones it showed (`ties_token`). A POST after everything was tied, from a second click or a second tab,
tells so and changes nothing.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

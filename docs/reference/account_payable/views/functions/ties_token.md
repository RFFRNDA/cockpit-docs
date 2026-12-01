# ties_token

A digest of the pairs shown to treasury, which the confirmation posts back.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ties_token(pairs)
```

## Remarks

The pairs themselves are never read from the browser: `ap_entry_apply_ties` works them out again, and
applies them only if they still digest to this, so an AP that moved since the page was drawn is not tied blind.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `pairs` | - | - |

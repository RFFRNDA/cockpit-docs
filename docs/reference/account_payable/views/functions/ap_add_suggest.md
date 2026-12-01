# ap_add_suggest

Up to `SUGGESTION_LIMIT` vendor names or project codes holding `q`, for the Add AP form's suggestions.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_add_suggest(request)
```

## Remarks

Both tables grow with ERP, so the page asks for the few that match what is typed instead of carrying all.`unknown` is true when nothing is listed and saving what was typed would not find an existing one: a project by
its code, a vendor as `resolve_vendor` finds it, which is why "pt abc" finds "PT. Abc" on save while a search of
the names does not.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

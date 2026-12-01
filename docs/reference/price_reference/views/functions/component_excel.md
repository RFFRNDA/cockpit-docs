# component_excel

The component list as the filter panel currently narrows it.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def component_excel(request)
```

## Remarks

The filtered queryset, not the page that happens to be open: what someone
asks for when they press the button is the list they just built, not its
first fifteen rows.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

# check

The materials a project needs, and where each can come from before a PR goes out.

## Definition

- **Type:** Function
- **Namespace:** `warehouse.views`

```python
def check(request)
```

## Remarks

The needs come from the project's MRP lines in IM4, or from a pasted list of codes and
quantities for a project IM4 has no MRP for. A pasted list is read from POST so a long one
does not outgrow the address.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

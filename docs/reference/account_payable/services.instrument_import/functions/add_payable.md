# add_payable

Create one payable from the Add AP form; returns `(column, message)` errors (empty when created).

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.instrument_import`

```python
def add_payable(values) -> list[tuple[str | None, str]]
```

## Remarks

Same rules as an import row (`TEMPLATE_HEADER` keys). A document that already
exists is an error here: a form must not silently overwrite a payable.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `values` | - | - |

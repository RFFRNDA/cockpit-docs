# edit_payable

`by` changes AP `pk` from the Edit AP form; returns `(column, message)` errors (empty when saved).

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.instrument_import`

```python
def edit_payable(by, pk, values) -> list[tuple[str | None, str]]
```

## Remarks

Same rules as an import row (`TEMPLATE_HEADER` keys), and all or nothing like `add_payable`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `pk` | - | - |
| `values` | - | - |

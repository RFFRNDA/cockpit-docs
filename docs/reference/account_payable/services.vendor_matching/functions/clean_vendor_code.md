# clean_vendor_code

The ERP vendor code as `VendorErpCode` keeps it: trimmed and cut to the column, so one odd value stops no sync.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.vendor_matching`

```python
def clean_vendor_code(code: str | None) -> str
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `code` | `str \| None` | - |

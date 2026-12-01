# clean_partner_name

The partner name as `ErpPartner` keeps it: trimmed and cut to the column, so one odd value stops no sync.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.erp_partner`

```python
def clean_partner_name(name: str | None) -> str
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `name` | `str \| None` | - |

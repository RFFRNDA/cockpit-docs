# remember

The `ErpPartner` of ERP partner ``source_id``, made when new, and renamed or given the tax number ERP has now.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.erp_partner`

```python
def remember(source_id: int, name: str | None, tax_number: str) -> ErpPartner
```

## Remarks

``tax_number`` is `vendor_matching.clean_tax_number` of the partner's NPWP.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `source_id` | `int` | - |
| `name` | `str \| None` | - |
| `tax_number` | `str` | - |

# reconcile

Bring ``partner`` to the name and tax number ERP gives now, without saving; the fields that changed.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.erp_partner`

```python
def reconcile(partner: ErpPartner, name: str | None, tax_number: str) -> list[str]
```

## Remarks

A blank name never replaces one already kept: a payment whose partner row the read did not return says nothing
about the name. The tax number is replaced as given, blank included, because ERP clearing it is a change.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `partner` | `ErpPartner` | - |
| `name` | `str \| None` | - |
| `tax_number` | `str` | - |

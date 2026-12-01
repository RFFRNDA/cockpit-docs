# api_pay_pib

Settle the tax of one PIB filing of a PO: the one named by `filingId`, else the PO's latest unpaid one.

## Definition

- **Type:** Function
- **Namespace:** `import_monitoring.views`

```python
def api_pay_pib(request)
```

## Remarks

A payment never creates a filing. A filing is a fact of its own (its id,
duty and VAT come from the customs office), so it is entered where it is
named: the customs page has no such form, and filings are added in the
Django admin. A PO with no unpaid filing answers 400, so a second click on
a paid PO changes nothing.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

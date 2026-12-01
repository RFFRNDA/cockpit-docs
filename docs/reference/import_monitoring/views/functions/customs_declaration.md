# customs_declaration

The declaration a customs request acts on, or None.

## Definition

- **Type:** Function
- **Namespace:** `import_monitoring.views`

```python
def customs_declaration(po_obj, data, open_rows)
```

## Remarks

A PO shipped in parts has a PIB filing per part, so a request that names one
(`filingId`) gets exactly that one. The customs page only picks a PO; for it
the latest declaration (highest id) among `open_rows` is the one meant: not
yet paid for a payment, not yet cleared for a release.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `po_obj` | - | - |
| `data` | - | - |
| `open_rows` | - | - |

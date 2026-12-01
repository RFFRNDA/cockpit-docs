# import_batch

Import every payment number of `fileobj` (.xlsx, `TEMPLATE_HEADER` column) as `by`'s batch, or none.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.batch_import`

```python
def import_batch(fileobj, by, *, draft=None, new_note=None) -> BatchImportResult
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `fileobj` | - | - |
| `by` | - | - |
| `draft` | - | `None` |
| `new_note` | - | `None` |

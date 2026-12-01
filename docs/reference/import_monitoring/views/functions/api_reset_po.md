# api_reset_po

Endpoint POST untuk mengatur ulang `stage_index` PO ke 0 dan mengosongkan `actual_date` jadwal tahap di atas tahap awal.

## Definition

- **Type:** Function
- **Namespace:** `import_monitoring.views`

```python
def api_reset_po(request, po_code)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `po_code` | - | - |

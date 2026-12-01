# ap_sync_erp

Treasury pulls draft payments, and re-reads synced ones, now instead of waiting for the ETL run.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_sync_erp(request)
```

## Remarks

Only starts the run, which outlives this request; the page asks`ap_sync_erp_status` how far it got.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

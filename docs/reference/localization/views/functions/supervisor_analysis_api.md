# supervisor_analysis_api

API endpoint to run Supervisor AI analysis over a specific date range or preset period (weekly/monthly).

## Definition

- **Type:** Function
- **Namespace:** `localization.views`

```python
def supervisor_analysis_api(request)
```

## Remarks

POST karena `query_supervisor_agent` menyimpan `SupervisorReport` baru.
Rentang tanggalnya tetap dibaca dari query string, jadi bentuk URL
yang dipanggil halaman landing tidak berubah.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

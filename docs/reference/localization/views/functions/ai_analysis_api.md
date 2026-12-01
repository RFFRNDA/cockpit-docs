# ai_analysis_api

API endpoint to run AI analysis for a specific project.

## Definition

- **Type:** Function
- **Namespace:** `localization.views`

```python
def ai_analysis_api(request, project_id)
```

## Remarks

POST, bukan GET: pemanggilannya menyimpan `ProjectAiReport` baru dan
signal-nya mengirim laporan itu ke Telegram.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | - |

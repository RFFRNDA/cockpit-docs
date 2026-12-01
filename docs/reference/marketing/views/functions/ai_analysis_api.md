# ai_analysis_api

API endpoint to run AI analysis for a specific project.

## Definition

- **Type:** Function
- **Namespace:** `marketing.views`

```python
def ai_analysis_api(request, project_id)
```

## Remarks

POST because each call saves a new `ProjectAiReport`, whose signal sends it to Telegram.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | - |

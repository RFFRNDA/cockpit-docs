# format_risk_summary

Reads report.warnings_data, maps type to sort weight, sorts descending, and builds HTML-formatted messages. Splits into multiple messages if exceeds 4096 chars.

## Definition

- **Type:** Function
- **Namespace:** `ai_core.services.telegram_service`

```python
def format_risk_summary(report) -> List[str]
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `report` | - | - |

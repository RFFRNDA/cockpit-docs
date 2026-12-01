# assess_all

`Risk` of every AP of `entries` (default: every AP with an amount), highest score first.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.services.risk_analytics`
- **Class:** `RiskAnalyticsService`

```python
def assess_all(entries=None, today=None)
```

## Remarks

APs of one score go oldest first, whatever order `entries` came in: without an ORDER BY PostgreSQL hands rows
back in whatever order they lie, and a page break among equal scores would move from request to request.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entries` | - | `None` |
| `today` | - | `None` |

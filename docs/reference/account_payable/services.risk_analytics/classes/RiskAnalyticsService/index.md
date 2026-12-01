# RiskAnalyticsService

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.risk_analytics`

```python
class RiskAnalyticsService
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BANK_RISK_COEFFICIENT](attributes/BANK_RISK_COEFFICIENT.md) | - |
| [LEVELS](attributes/LEVELS.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [assess](methods/assess.md) | `Risk` of one AP with an amount; None without one. |
| [assess_all](methods/assess_all.md) | `Risk` of every AP of `entries` (default: every AP with an amount), highest score first. |
| [entries](methods/entries.md) | The APs that can be scored (those with an amount), loaded with what `assess` reads. |
| [is_bank_vendor](methods/is_bank_vendor.md) | - |
| [level_counts](methods/level_counts.md) | `{level: APs}` of `risks`, every level present. |

# account_payable.services.risk_analytics

Risk score of each AP, computed when it is read.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.risk_analytics`

## Remarks

The score rests on the AP's age, which grows every day, so a stored score is stale by the next morning.`account_payable_riskanalysis` held one until migration 0042 dropped it.

## Classes

| Class | Description |
| :--- | :--- |
| [Risk](classes/Risk/index.md) | The score of one AP and the parts it is made of, each from 0 to 1. |
| [RiskAnalyticsService](classes/RiskAnalyticsService/index.md) | Layanan untuk menghitung skor risiko dan mengelompokkan tingkat risiko setiap `APEntry` yang memiliki nominal. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [LEVELS](attributes/LEVELS.md) | Tuple empat tingkat kategori risiko (`'LOW'`, `'MEDIUM'`, `'HIGH'`, `'CRITICAL'`) dari rendah ke kritis. |

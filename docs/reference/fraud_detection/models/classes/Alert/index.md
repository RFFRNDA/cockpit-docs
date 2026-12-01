# Alert

One match of one rule version, identified by what it matched (`fingerprint`).

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class Alert
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [currency](attributes/currency.md) | - |
| [detected_at](attributes/detected_at.md) | - |
| [exposure](attributes/exposure.md) | - |
| [fingerprint](attributes/fingerprint.md) | - |
| [last_seen_at](attributes/last_seen_at.md) | - |
| [objects](attributes/objects.md) | - |
| [risk_score](attributes/risk_score.md) | - |
| [rule](attributes/rule.md) | The catalog entry this alert was raised by; None for a rule since removed. |
| [rule_key](attributes/rule_key.md) | - |
| [rule_version](attributes/rule_version.md) | - |
| [severity](attributes/severity.md) | - |
| [status_label](attributes/status_label.md) | Label of `status`, which only `with_status()` annotates. |
| [summary](attributes/summary.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [decide](methods/decide.md) | Record a reviewer's decision. The note is the reason, and it is required. |
| [evidence_version](methods/evidence_version.md) | A hash of what the alert says and every row behind it, so an agent's reading of it can be dated. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

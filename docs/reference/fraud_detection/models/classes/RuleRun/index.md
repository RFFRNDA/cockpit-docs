# RuleRun

One rule a scan ran to the end. A rule switched off or failing in a scan has none, so the risk score does not read its alerts as no longer matched when they were simply not checked.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class RuleRun
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [rule_key](attributes/rule_key.md) | CharField kunci aturan deteksi yang berjalan tuntas dalam satu `ScanRun`. |
| [scan](attributes/scan.md) | ForeignKey (`CASCADE`) ke `ScanRun` induk pelaksanaan aturan ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada pasangan `scan` dan `rule_key`. |

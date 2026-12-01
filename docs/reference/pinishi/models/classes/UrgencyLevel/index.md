# UrgencyLevel

How soon a batch's goods are needed, or its lead time must start; read by `PurchasingPlan.urgency_level`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.TextChoices`

```python
class UrgencyLevel
```

## Remarks

Not "Tinggi"/"Sedang": the AI insights on the same dashboard rate risk with those words, and a batch two
weeks out is a medium risk there. "Kritis" is shared with the AI card status: both are the worst state (BAD)
of what they rate, so the word never ranks one thing two ways.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CRITICAL](attributes/CRITICAL.md) | Tingkat urgensi 'critical' (`Kritis`) ketika tanggal pakai terlewat atau proyeksi tiba melampaui tanggal pakai. |
| [HIGH](attributes/HIGH.md) | Tingkat urgensi 'high' (`Segera`) ketika tenggat berada dalam rentang `URGENCY_HIGH_DAYS`. |
| [MEDIUM](attributes/MEDIUM.md) | Tingkat urgensi 'medium' (`Dekat`) ketika tenggat berada dalam rentang `URGENCY_MEDIUM_DAYS`. |

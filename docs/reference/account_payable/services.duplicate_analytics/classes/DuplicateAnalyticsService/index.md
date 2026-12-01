# DuplicateAnalyticsService

Layanan untuk mendeteksi pasangan `APEntry` berindikasi duplikat langsung dari database saat dibaca.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.duplicate_analytics`

```python
class DuplicateAnalyticsService
```

## Methods

| Method | Description |
| :--- | :--- |
| [duplicate_dashboard](methods/duplicate_dashboard.md) | Mengembalikan total pasangan duplikat dan detail maksimal 50 pasangan pertama beserta aturan, skor keyakinan, dan alasannya. |
| [pairs](methods/pairs.md) | Every `DuplicatePair`, same-document pairs first; one query. |

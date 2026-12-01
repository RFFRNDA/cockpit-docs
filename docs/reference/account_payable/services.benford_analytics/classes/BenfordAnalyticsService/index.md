# BenfordAnalyticsService

Layanan analitik yang mengevaluasi distribusi digit pertama nominal `APEntry` bernilai positif terhadap Hukum Benford.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.benford_analytics`

```python
class BenfordAnalyticsService
```

## Methods

| Method | Description |
| :--- | :--- |
| [benford_analysis](methods/benford_analysis.md) | Menghitung frekuensi dan persentase aktual digit pertama 1–9 dari `APEntry` bernominal positif beserta nilai teoretis Hukum Benford. |
| [benford_dashboard](methods/benford_dashboard.md) | Mengembalikan hasil perhitungan `benford_analysis` untuk tampilan dashboard Benford. |

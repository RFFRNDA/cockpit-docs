# Risk

The score of one AP and the parts it is made of, each from 0 to 1.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.risk_analytics`
- **Bases:** `NamedTuple`

```python
class Risk
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [age_days](attributes/age_days.md) | Umur AP dalam satuan hari pada tanggal penilaian risiko. |
| [amount_score](attributes/amount_score.md) | Skor komponen besaran nominal AP antara 0 hingga 1 berdasarkan rasio nominal terhadap 10 miliar. |
| [currency_score](attributes/currency_score.md) | Skor komponen mata uang (`0.8` untuk USD/EUR dan `0.2` untuk lainnya). |
| [document_score](attributes/document_score.md) | Skor komponen kelengkapan nomor dokumen (`1.0` jika `entry.numbers` ada, `0.0` jika kosong). |
| [entry](attributes/entry.md) | Instance `APEntry` yang dinilai skor risikonya. |
| [overdue_score](attributes/overdue_score.md) | Skor komponen umur AP antara 0 hingga 1 berdasarkan rasio umur hari terhadap 180 hari. |
| [risk_level](attributes/risk_level.md) | Kategori tingkat risiko (`LOW`, `MEDIUM`, `HIGH`, atau `CRITICAL`) berdasarkan `risk_score`. |
| [risk_score](attributes/risk_score.md) | Skor risiko total berbobot milik AP setelah penerapan `BANK_RISK_COEFFICIENT` bila vendornya bank. |
| [vendor_score](attributes/vendor_score.md) | Skor komponen jenis vendor (`0.1` untuk vendor bank dan `0.5` untuk non-bank). |

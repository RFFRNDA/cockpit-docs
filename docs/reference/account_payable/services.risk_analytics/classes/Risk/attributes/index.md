# Attributes (Risk)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [age_days](age_days.md) | `int` | Umur AP dalam satuan hari pada tanggal penilaian risiko. |
| [amount_score](amount_score.md) | `float` | Skor komponen besaran nominal AP antara 0 hingga 1 berdasarkan rasio nominal terhadap 10 miliar. |
| [currency_score](currency_score.md) | `float` | Skor komponen mata uang (`0.8` untuk USD/EUR dan `0.2` untuk lainnya). |
| [document_score](document_score.md) | `float` | Skor komponen kelengkapan nomor dokumen (`1.0` jika `entry.numbers` ada, `0.0` jika kosong). |
| [entry](entry.md) | `APEntry` | Instance `APEntry` yang dinilai skor risikonya. |
| [overdue_score](overdue_score.md) | `float` | Skor komponen umur AP antara 0 hingga 1 berdasarkan rasio umur hari terhadap 180 hari. |
| [risk_level](risk_level.md) | `str` | Kategori tingkat risiko (`LOW`, `MEDIUM`, `HIGH`, atau `CRITICAL`) berdasarkan `risk_score`. |
| [risk_score](risk_score.md) | `float` | Skor risiko total berbobot milik AP setelah penerapan `BANK_RISK_COEFFICIENT` bila vendornya bank. |
| [vendor_score](vendor_score.md) | `float` | Skor komponen jenis vendor (`0.1` untuk vendor bank dan `0.5` untuk non-bank). |

# Attributes (budget_cash.views)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ALERT_FORECAST_OVER](ALERT_FORECAST_OVER.md) | - | Label peringatan `'Diramal lewat anggaran'` untuk proyek yang ramalan akhir materialnya melebihi anggaran. |
| [ALERT_OVERCOMMITTED](ALERT_OVERCOMMITTED.md) | - | Label peringatan `'Lewat anggaran'` untuk proyek yang memiliki baris IPP overcommitted. |
| [logger](logger.md) | - | Instance logger modul `budget_cash.views` untuk mencatat kegagalan pembacaan dokumen live dari ERP. |
| [STATE_LABELS](STATE_LABELS.md) | - | Kamus pemetaan kode status kesehatan (`GOOD`, `WARN`, `BAD`, `INFO`, `EMPTY`) ke label teks bahasa Indonesia. |
| [TABS](TABS.md) | - | Daftar tuple `(key, label)` lima tab yang tersedia pada halaman detail proyek Budget and Cash. |

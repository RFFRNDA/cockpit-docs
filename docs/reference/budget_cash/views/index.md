# budget_cash.views

Halaman Budget and Cash: portfolio proyek, dan satu halaman per proyek bertab.

## Definition

- **Type:** Module
- **Module:** Budget Cash
- **Namespace:** `budget_cash.views`

## Remarks

Semua angka datang dari `budget_cash/services.py`; view ini cuma memilih tab dan
menyusun kotak angka. Akses per modul dijaga `AppAccessMiddleware` lewat namespace
URL `budget_cash`, jadi tidak ada penjaga tambahan di sini.

## Classes

| Class | Description |
| :--- | :--- |
| [Alert](classes/Alert/index.md) | Dataclass pill peringatan proyek (`severity` dan `title`) yang ditampilkan pada daftar portfolio. |
| [Tile](classes/Tile/index.md) | One box of the figure strip, drawn by the shared health tile (design doc 18 §3). |

## Functions

| Function | Description |
| :--- | :--- |
| [account_document_lines](functions/account_document_lines.md) | The PO and vendor bill lines of one control account, read live from the ERP, for its drawer. |
| [account_documents](functions/account_documents.md) | Drawer for one control account: its figures and materials from the last sync, at once. |
| [may_see_sync](functions/may_see_sync.md) | Who sees how the scheduled sync last ended: the people who run every other ERP sync, as the WBS sync does. |
| [portfolio](functions/portfolio.md) | View halaman utama portfolio Budget and Cash yang merangkum status anggaran, kas, dan peringatan tiap proyek. |
| [project_detail](functions/project_detail.md) | View halaman detail proyek Budget and Cash bertab (`cost`, `material`, `wbs`, `cash`, `insight`) beserta strip tile kesehatannya. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ALERT_FORECAST_OVER](attributes/ALERT_FORECAST_OVER.md) | Label peringatan `'Diramal lewat anggaran'` untuk proyek yang ramalan akhir materialnya melebihi anggaran. |
| [ALERT_OVERCOMMITTED](attributes/ALERT_OVERCOMMITTED.md) | Label peringatan `'Lewat anggaran'` untuk proyek yang memiliki baris IPP overcommitted. |
| [logger](attributes/logger.md) | Instance logger modul `budget_cash.views` untuk mencatat kegagalan pembacaan dokumen live dari ERP. |
| [STATE_LABELS](attributes/STATE_LABELS.md) | Kamus pemetaan kode status kesehatan (`GOOD`, `WARN`, `BAD`, `INFO`, `EMPTY`) ke label teks bahasa Indonesia. |
| [TABS](attributes/TABS.md) | Daftar tuple `(key, label)` lima tab yang tersedia pada halaman detail proyek Budget and Cash. |

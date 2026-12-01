# project_finance.services

Data default project_finance.

## Definition

- **Type:** Module
- **Module:** Project Finance
- **Namespace:** `project_finance.services`

## Remarks

`seed_project_finance_defaults()` dulu tinggal di `views.py`. Ia bukan seeder
data demo — pemicunya view `project_reset`, yaitu tombol "Reset Master Data"
yang memang ditekan orang — tapi tempatnya tetap salah: `views.py` mengurus
request dan response, bukan menyimpan 25 baris definisi anggaran default.

Fungsi ini menghapus seluruh CostItem proyek yang bersangkutan sebelum
mengisinya ulang, jadi pemanggilnya wajib memastikan itu memang yang diminta
penggunanya. Template workflow bawaan harus sudah terpasang lebih dulu; kalau
belum, fungsi ini berhenti dengan WorkflowTemplatesMissing alih-alih
memasangnya sendiri — lihat workflow_defaults.py.

## Functions

| Function | Description |
| :--- | :--- |
| [seed_project_finance_defaults](functions/seed_project_finance_defaults.md) | Seeds the 25 default cost items for the project, matching the original project_finance.md specifications. Also links to matching purchasing plans if available. |

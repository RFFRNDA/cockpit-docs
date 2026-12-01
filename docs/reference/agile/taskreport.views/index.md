# agile.taskreport.views

The three Reporting Task pages and the one write they have: asking the AI agent to summarise a person.

## Definition

- **Type:** Module
- **Module:** Agile
- **Namespace:** `agile.taskreport.views`

## Functions

| Function | Description |
| :--- | :--- |
| [report_bugs](functions/report_bugs.md) | View GET yang merender laporan bug terbuka per level, kelompok umur, tren mingguan, dan daftar bug terlama. |
| [report_overview](functions/report_overview.md) | View GET yang merender ringkasan performa kerja, grafik throughput, sebaran jenis, bukti kerja intern, permintaan bantuan, dan umur item terbuka. |
| [report_people](functions/report_people.md) | View GET yang merender daftar kinerja per orang terpisah antara Employees dan Interns beserta status ringkasan AI. |
| [report_summary_create](functions/report_summary_create.md) | Endpoint POST untuk memicu agen AI agile_task_report membuat ringkasan kinerja satu pengguna pada periode tertentu. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [GROUP_LABELS](attributes/GROUP_LABELS.md) | Pemetaan kode kelompok ke label tampilan untuk filter Both, Employees, dan Interns. |
| [PERIOD_CHOICES](attributes/PERIOD_CHOICES.md) | Tuple pilihan preset rentang periode laporan yaitu 14 hari, 30 hari, dan bulan berjalan. |
| [SOURCE_LABELS](attributes/SOURCE_LABELS.md) | Pemetaan kode sumber data ke label tampilan untuk filter Kanban, Scrum, dan Both. |

# Classes (gl_analytics.views)

| Class | Description |
| :--- | :--- |
| [GLAnalyticsTableApiView](GLAnalyticsTableApiView/index.md) | Class-based API view yang mengembalikan data tabel berpaginasi dalam JSON untuk anomali dan temuan GL. |
| [GLImportView](GLImportView/index.md) | Upload the ledger export. Each upload replaces every row: the export has no line id to match a row on. |
| [GLProcurementSearchView](GLProcurementSearchView/index.md) | Class-based API view untuk mencari hingga 100 baris `GLEntry` berdasarkan kata kunci pada kolom `label`. |
| [GLResetView](GLResetView/index.md) | Class-based view POST untuk menyetel ulang data GL ke kondisi bawaan melalui management command `seed_gl_data`. |

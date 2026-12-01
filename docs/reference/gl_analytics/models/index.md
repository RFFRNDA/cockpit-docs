# gl_analytics.models

Model baris ekspor buku besar General Ledger (`GLEntry`) beserta QuerySet pendukung anotasi saldonya.

## Definition

- **Type:** Module
- **Module:** Gl Analytics
- **Namespace:** `gl_analytics.models`

## Classes

| Class | Description |
| :--- | :--- |
| [GLEntry](classes/GLEntry/index.md) | One line of the ledger export. The export carries no line id, so an upload replaces the whole table. |
| [GLEntryQuerySet](classes/GLEntryQuerySet/index.md) | QuerySet khusus `GLEntry` untuk menganotasi kolom turunan saldo (`debit - credit`). |

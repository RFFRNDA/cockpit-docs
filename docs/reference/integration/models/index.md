# integration.models

Model katalog metadata ClickHouse untuk database, tabel, kolom, profil kolom, serta model dasar penanda asal baris ERP.

## Definition

- **Type:** Module
- **Module:** Integration
- **Namespace:** `integration.models`

## Classes

| Class | Description |
| :--- | :--- |
| [ClickHouseColumn](classes/ClickHouseColumn/index.md) | Metadata for a column in a ClickHouse table. |
| [ClickHouseColumnProfile](classes/ClickHouseColumnProfile/index.md) | Persisted profiling statistics for a ClickHouse column. |
| [ClickHouseDatabase](classes/ClickHouseDatabase/index.md) | Represents a ClickHouse logical database (excluding system databases). |
| [ClickHouseTable](classes/ClickHouseTable/index.md) | Represents a table (or view) inside a ClickHouse database. |
| [ERPSourceBase](classes/ERPSourceBase/index.md) | Fields every origin marker shares: `source_table`, `source_id`, `synced_at`. |

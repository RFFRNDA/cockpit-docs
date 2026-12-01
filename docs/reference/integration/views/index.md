# integration.views

View Django untuk menampilkan katalog data ClickHouse, Data Explorer dengan paginasi serta ekspor CSV, dan profil statistik kolom JSON.

## Definition

- **Type:** Module
- **Module:** Integration
- **Namespace:** `integration.views`

## Functions

| Function | Description |
| :--- | :--- |
| [catalog_view](functions/catalog_view.md) | Render the ClickHouse data catalog with backend pagination, search, and filtering. |
| [column_profile_view](functions/column_profile_view.md) | Return profiling statistics for a single column as JSON. |
| [explorer_view](functions/explorer_view.md) | Data Explorer for a ClickHouse table. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [EXPLORER_EXPORT_MAX](attributes/EXPLORER_EXPORT_MAX.md) | Batas maksimum jumlah baris per halaman untuk unduhan CSV di explorer ClickHouse sebesar 10.000 baris. |
| [EXPLORER_PAGE_MAX](attributes/EXPLORER_PAGE_MAX.md) | Batas maksimum jumlah baris per halaman yang ditampilkan di explorer ClickHouse sebesar 100 baris. |
| [EXPLORER_PREVIEW_MAX](attributes/EXPLORER_PREVIEW_MAX.md) | Batas maksimum total baris yang dapat ditampilkan saat mode preview explorer ClickHouse aktif sebesar 100 baris. |

# price_reference.views

Search what has been paid for a component, and see where each number came from.

## Definition

- **Type:** Module
- **Module:** Price Reference
- **Namespace:** `price_reference.views`

## Remarks

WHY THE SEARCH BOX IS THE FILTER PANEL
---------------------------------------

Both tables here are declared once as a `TableSpec`, and the column headers, the
filter panel and the paginated footer are all read from that declaration. So the
way to search for a component is the Name and Code filters in the panel, not a
box this page draws for itself. A page that draws its own would have to keep its
box and the declaration saying the same thing, and the two drift.

WHY A SEARCH IS RECORDED
-------------------------

A search that names a component stores the text and how many rows came back.
That is the only way to learn how much of what people look for is not in the
purchase history at all, and the answer decides whether a second price source is
worth building. Asking people that question produces an impression; counting the
empty answers produces a number.

Only the full page records it. The fragment endpoints answer page clicks on a
search that was already recorded, and counting those would turn one question
into as many rows as the asker had patience for.

WHY THE DETAIL PAGE EXISTS
---------------------------

The list can only show one price per component, and one price is exactly the
shape that gets misused. The detail page carries the purchases behind it with
their dates, quantities, units, vendors and currencies, so the figure can be
judged rather than copied.

## Functions

| Function | Description |
| :--- | :--- |
| [component](functions/component.md) | One component and the purchases the price on the list came from. |
| [component_delete](functions/component_delete.md) | Remove an item that exists only here, and the prices under it. |
| [component_edit](functions/component_edit.md) | Correct an item that exists only here. |
| [component_excel](functions/component_excel.md) | The component list as the filter panel currently narrows it. |
| [component_new](functions/component_new.md) | Record an item nobody has bought, so it can be found at all. |
| [component_observations_excel](functions/component_observations_excel.md) | Every price recorded against one component, whatever its origin. |
| [component_rows](functions/component_rows.md) | The purchases table on its own, fetched a page at a time. |
| [import_prices](functions/import_prices.md) | Upload a sheet of quoted prices. |
| [import_template](functions/import_template.md) | An empty sheet with the columns the upload expects. |
| [manual_rows](functions/manual_rows.md) | The hand-entered table on its own, fetched a page at a time. |
| [observation_delete](functions/observation_delete.md) | Endpoint POST yang memeriksa izin tulis, menghapus `PurchaseObservation` bertanda manual, dan menyegarkan `manual_count` komponen. |
| [observation_edit](functions/observation_edit.md) | Correct a price somebody typed. Purchase history is not reachable here. |
| [observation_new](functions/observation_new.md) | Add one quoted price to a component, whatever the component's origin. |
| [search](functions/search.md) | The component list, with the filter panel that searches it. |
| [search_rows](functions/search_rows.md) | The component table on its own, fetched a page at a time. |
| [sync](functions/sync.md) | The page that starts a pull and shows how the last one went. |
| [sync_start](functions/sync_start.md) | Light one run, then answer without waiting for it to finish. |
| [sync_status](functions/sync_status.md) | Endpoint GET JSON yang membaca status proses sinkronisasi ERP melalui `integration.erp_run.status_view`. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [APP_SLUG](attributes/APP_SLUG.md) | Slug modul `'price_reference'` yang dipakai pada pemeriksaan hak akses tulis. |
| [component_table_spec](attributes/component_table_spec.md) | Deklarasi `TableSpec` untuk daftar komponen pada halaman pencarian Price Reference. |
| [manual_table_spec](attributes/manual_table_spec.md) | Deklarasi `TableSpec` untuk tabel observasi harga manual pada halaman detail komponen. |
| [observation_table_spec](attributes/observation_table_spec.md) | Deklarasi `TableSpec` untuk tabel observasi harga pembelian ERP pada halaman detail komponen. |
| [SEARCH_PARAMS](attributes/SEARCH_PARAMS.md) | Tuple nama parameter query string (`'name'`, `'code'`) yang menandakan pencarian komponen untuk dicatat ke `SearchLog`. |

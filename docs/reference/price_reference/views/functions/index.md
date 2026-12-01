# Functions (price_reference.views)

| Function | Description |
| :--- | :--- |
| [component](component.md) | One component and the purchases the price on the list came from. |
| [component_delete](component_delete.md) | Remove an item that exists only here, and the prices under it. |
| [component_edit](component_edit.md) | Correct an item that exists only here. |
| [component_excel](component_excel.md) | The component list as the filter panel currently narrows it. |
| [component_new](component_new.md) | Record an item nobody has bought, so it can be found at all. |
| [component_observations_excel](component_observations_excel.md) | Every price recorded against one component, whatever its origin. |
| [component_rows](component_rows.md) | The purchases table on its own, fetched a page at a time. |
| [import_prices](import_prices.md) | Upload a sheet of quoted prices. |
| [import_template](import_template.md) | An empty sheet with the columns the upload expects. |
| [manual_rows](manual_rows.md) | The hand-entered table on its own, fetched a page at a time. |
| [observation_delete](observation_delete.md) | Endpoint POST yang memeriksa izin tulis, menghapus `PurchaseObservation` bertanda manual, dan menyegarkan `manual_count` komponen. |
| [observation_edit](observation_edit.md) | Correct a price somebody typed. Purchase history is not reachable here. |
| [observation_new](observation_new.md) | Add one quoted price to a component, whatever the component's origin. |
| [search](search.md) | The component list, with the filter panel that searches it. |
| [search_rows](search_rows.md) | The component table on its own, fetched a page at a time. |
| [sync](sync.md) | The page that starts a pull and shows how the last one went. |
| [sync_start](sync_start.md) | Light one run, then answer without waiting for it to finish. |
| [sync_status](sync_status.md) | Endpoint GET JSON yang membaca status proses sinkronisasi ERP melalui `integration.erp_run.status_view`. |

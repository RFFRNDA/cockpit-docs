# explorer_view

Data Explorer for a ClickHouse table.

## Definition

- **Type:** Function
- **Namespace:** `integration.views`

```python
def explorer_view(request, db_name, table_name)
```

## Remarks

Features:
* Pagination (``page`` / ``page_size``) – defaults 1 / 20, at most ``EXPLORER_PAGE_MAX`` a page.
* Search (``q``) – performs ``LIKE`` on all string columns.
* Sorting (``sort`` and ``dir``) – column name and direction (asc/desc).
* Preview toggle (``preview=1``) – forces a maximum of ``EXPLORER_PREVIEW_MAX`` rows irrespective of
  ``page_size``.
* CSV export (``export=csv``) – the rows of one page, at most ``EXPLORER_EXPORT_MAX``.
* Column statistics (row count, null %, distinct values, duplicate %, min/max/avg,
  freshness) — hanya yang sudah tersimpan di katalog; sisanya dimuat per
  kolom lewat ``column_profile_view`` saat diklik.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `db_name` | - | - |
| `table_name` | - | - |

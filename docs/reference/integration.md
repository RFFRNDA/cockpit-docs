# integration

## `integration.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ClickHouseColumn` | Metadata for a column in a ClickHouse table. |
| `ClickHouseColumnProfile` | Persisted profiling statistics for a ClickHouse column. |
| `ClickHouseDatabase` | Represents a ClickHouse logical database (excluding system databases). |
| `ClickHouseTable` | Represents a table (or view) inside a ClickHouse database. |
| `ERPSourceBase` | Fields every origin marker shares: `source_table`, `source_id`, `synced_at`. |

### `class integration.models.ClickHouseColumn`

```python
class ClickHouseColumn
```

**Bases:** `models.Model`

Metadata for a column in a ClickHouse table.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `compression_codec` | - | - |
| `created_at` | - | - |
| `default_expression` | - | - |
| `is_primary_key` | - | - |
| `name` | - | - |
| `table` | - | - |
| `type` | - | - |

### `class integration.models.ClickHouseColumnProfile`

```python
class ClickHouseColumnProfile
```

**Bases:** `models.Model`

Persisted profiling statistics for a ClickHouse column.

The ``stats`` JSON stores the same keys returned by ``profile_table``:
row_count, null_count, null_percent, distinct_count, duplicate_percent,
min, max, average, freshness.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `column` | - | - |
| `refreshed_at` | - | - |
| `stats` | - | - |

### `class integration.models.ClickHouseDatabase`

```python
class ClickHouseDatabase
```

**Bases:** `models.Model`

Represents a ClickHouse logical database (excluding system databases).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `name` | - | - |

### `class integration.models.ClickHouseTable`

```python
class ClickHouseTable
```

**Bases:** `models.Model`

Represents a table (or view) inside a ClickHouse database.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `database` | - | - |
| `engine` | - | - |
| `is_temporary` | - | - |
| `is_view` | - | - |
| `name` | - | - |
| `row_count` | - | - |

### `class integration.models.ERPSourceBase`

```python
class ERPSourceBase
```

**Bases:** `models.Model`

Fields every origin marker shares: `source_table`, `source_id`, `synced_at`.

One marker table per target model rather than one generic table, so each
marker has a typed FK to its target. Only what the markers share lives
here: the source table, the row id there, and when the marker was written.
The target's FK and the marker's unique key are declared by each marker.

Baris model target yang **tidak** punya penanda adalah baris yang diisi
manusia -- lewat CSV, admin, atau form -- dan ETL tidak pernah boleh
menyentuhnya. Itulah pertanyaan yang tidak bisa dijawab `update_or_create`
biasa, dan alasan tabel penanda ini ada terpisah dari kolomnya sendiri.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `objects` | - | - |
| `source_id` | - | - |
| `source_table` | - | - |
| `synced_at` | - | - |

## `integration.views`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `catalog_view` | Render the ClickHouse data catalog with backend pagination, search, and filtering. |
| `column_profile_view` | Return profiling statistics for a single column as JSON. |
| `explorer_view` | Data Explorer for a ClickHouse table. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `EXPLORER_EXPORT_MAX` | - | - |
| `EXPLORER_PAGE_MAX` | - | - |
| `EXPLORER_PREVIEW_MAX` | - | - |

### `integration.views.catalog_view`

```python
def integration.views.catalog_view(request)
```

Render the ClickHouse data catalog with backend pagination, search, and filtering.

### `integration.views.column_profile_view`

```python
def integration.views.column_profile_view(request, db_name, table_name, column_name)
```

Return profiling statistics for a single column as JSON.

Profil yang tersimpan dan masih dalam TTL dikembalikan apa adanya — nol
query ke ClickHouse. Kalau belum ada atau sudah basi, kolom itu (satu
kolom saja) diprofil ulang lalu disimpan. ``?refresh=1`` memaksa hitung
ulang.

### `integration.views.explorer_view`

```python
def integration.views.explorer_view(request, db_name, table_name)
```

Data Explorer for a ClickHouse table.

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

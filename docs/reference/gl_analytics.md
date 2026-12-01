# gl_analytics

## `gl_analytics.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `GLEntry` | One line of the ledger export. The export carries no line id, so an upload replaces the whole table. |
| `GLEntryQuerySet` | - |

### `class gl_analytics.models.GLEntry`

```python
class GLEntry
```

**Bases:** `models.Model`

One line of the ledger export. The export carries no line id, so an upload replaces the whole table.

The export's combined columns are not kept beside their parts: `Project/Code` and `Cost Center/Code` give
their code to `project_code` and `cost_center_code` at upload, and `balance` is debit less credit, read
from the two (dropped as stored columns in migration 0005).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `account` | - | - |
| `account_code` | - | - |
| `amount_in_currency` | - | - |
| `analytic_account` | - | - |
| `cost_center` | - | - |
| `cost_center_code` | - | - |
| `credit` | - | - |
| `currency` | - | - |
| `currency_rate` | - | - |
| `date` | - | - |
| `debit` | - | - |
| `fa_object_asset_name` | - | - |
| `fa_object_code` | - | - |
| `fund_code` | - | - |
| `id_number` | - | - |
| `journal` | - | - |
| `journal_entry` | - | - |
| `label` | - | - |
| `number_payment` | - | - |
| `objects` | - | - |
| `partner` | - | - |
| `project` | - | - |
| `project_code` | - | - |
| `quantity` | - | - |
| `reference` | - | - |
| `status` | - | - |
| `voucher_text` | - | - |
| `voucher_type` | - | - |
| `wbs` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `balance` | Debit less credit, what ERP's `account_move_line.balance` is, for one row read without `with_balance`. |

##### `balance`

```python
def balance()
```

Debit less credit, what ERP's `account_move_line.balance` is, for one row read without `with_balance`.

A cached property, not a property: a row of `with_balance` holds the annotation under this name instead.

### `class gl_analytics.models.GLEntryQuerySet`

```python
class GLEntryQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `with_balance` | Annotate `balance`, debit less credit, the one place a query computes it; a page sorts on it too. |

##### `with_balance`

```python
def with_balance()
```

Annotate `balance`, debit less credit, the one place a query computes it; a page sorts on it too.

## `gl_analytics.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `GLAnalyticsTableApiView` | - |
| `GLImportView` | Upload the ledger export. Each upload replaces every row: the export has no line id to match a row on. |
| `GLProcurementSearchView` | - |
| `GLResetView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `all_entries` | - |
| `check_empty` | Render the empty state when the ledger has no rows. |
| `check_entries_exist` | - |
| `code_after_slash` | The code in an export column shaped `<name>/<code>` (`Project/Code`, `Cost Center/Code`); None without a '/'. |
| `entry_detail` | - |
| `get_page_obj` | - |
| `level_10_funding` | - |
| `level_11_currency` | - |
| `level_12_payments` | - |
| `level_13_fraud` | - |
| `level_14_evm` | - |
| `level_15_executive` | - |
| `level_1_data_quality` | - |
| `level_2_financials` | - |
| `level_3_projects` | - |
| `level_4_wbs` | - |
| `level_5_cost_centers` | - |
| `level_6_vendors` | - |
| `level_7_procurement` | - |
| `level_8_cash_flow` | - |
| `level_9_journals` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `OVERRUN_ELEVATED` | - | - |
| `OVERRUN_NORMAL` | - | - |
| `OVERRUN_SPIKE` | - | - |
| `logger` | - | - |

### `class gl_analytics.views.GLAnalyticsTableApiView`

```python
class GLAnalyticsTableApiView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |

##### `get`

```python
def get(request)
```

### `class gl_analytics.views.GLImportView`

```python
class GLImportView
```

**Bases:** `View`

Upload the ledger export. Each upload replaces every row: the export has no line id to match a row on.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `post` | - |

##### `get`

```python
def get(request)
```

##### `post`

```python
def post(request)
```

### `class gl_analytics.views.GLProcurementSearchView`

```python
class GLProcurementSearchView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |

##### `get`

```python
def get(request)
```

### `class gl_analytics.views.GLResetView`

```python
class GLResetView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request)
```

### `gl_analytics.views.all_entries`

```python
def gl_analytics.views.all_entries(request)
```

### `gl_analytics.views.check_empty`

```python
def gl_analytics.views.check_empty(request, has_rows=False)
```

Render the empty state when the ledger has no rows.

has_rows=True means the page's own query already returned rows, which proves
the ledger is not empty, so the exists() query is skipped.

ponytail: has_rows=False always runs exists(), even for a page whose query
covers the whole ledger and so already knows it is empty. That costs one
extra query on an empty ledger only; a tri-state flag would remove it.

### `gl_analytics.views.check_entries_exist`

```python
def gl_analytics.views.check_entries_exist()
```

### `gl_analytics.views.code_after_slash`

```python
def gl_analytics.views.code_after_slash(combined)
```

The code in an export column shaped `<name>/<code>` (`Project/Code`, `Cost Center/Code`); None without a '/'.

### `gl_analytics.views.entry_detail`

```python
def gl_analytics.views.entry_detail(request, pk)
```

### `gl_analytics.views.get_page_obj`

```python
def gl_analytics.views.get_page_obj(request, queryset_or_list, page_size=20, param_name='page', count=None)
```

### `gl_analytics.views.level_10_funding`

```python
def gl_analytics.views.level_10_funding(request)
```

### `gl_analytics.views.level_11_currency`

```python
def gl_analytics.views.level_11_currency(request)
```

### `gl_analytics.views.level_12_payments`

```python
def gl_analytics.views.level_12_payments(request)
```

### `gl_analytics.views.level_13_fraud`

```python
def gl_analytics.views.level_13_fraud(request)
```

### `gl_analytics.views.level_14_evm`

```python
def gl_analytics.views.level_14_evm(request)
```

### `gl_analytics.views.level_15_executive`

```python
def gl_analytics.views.level_15_executive(request)
```

### `gl_analytics.views.level_1_data_quality`

```python
def gl_analytics.views.level_1_data_quality(request)
```

### `gl_analytics.views.level_2_financials`

```python
def gl_analytics.views.level_2_financials(request)
```

### `gl_analytics.views.level_3_projects`

```python
def gl_analytics.views.level_3_projects(request)
```

### `gl_analytics.views.level_4_wbs`

```python
def gl_analytics.views.level_4_wbs(request)
```

### `gl_analytics.views.level_5_cost_centers`

```python
def gl_analytics.views.level_5_cost_centers(request)
```

### `gl_analytics.views.level_6_vendors`

```python
def gl_analytics.views.level_6_vendors(request)
```

### `gl_analytics.views.level_7_procurement`

```python
def gl_analytics.views.level_7_procurement(request)
```

### `gl_analytics.views.level_8_cash_flow`

```python
def gl_analytics.views.level_8_cash_flow(request)
```

### `gl_analytics.views.level_9_journals`

```python
def gl_analytics.views.level_9_journals(request)
```

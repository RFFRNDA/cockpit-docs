# currency

## `currency.models`

Currencies and their rate to IDR, for every app that needs an IDR figure.

finance was the first user and created the tables, so they keep finance's
table names (`db_table`): moving the models here changed no database object.
finance and account_payable both point here; neither imports the other for a
rate.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Currency` | - |
| `CurrencyConverter` | A rate to IDR on a day. A day may hold several: one per distinct value, whoever gave it. |
| `CurrencyConverterSource` | The ERP row a `CurrencyConverter` rate was read from, for ETL that runs again and again. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `rates_added` | - | - |

### `class currency.models.Currency`

```python
class Currency
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `latest_conversion` | - | The rate of the latest date; of that date's rates, the one ERP gave (`CurrencyConverter.erp_first`). |
| `latest_value_to_idr` | - | - |
| `objects` | - | - |
| `remark` | - | - |
| `symbol` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `conversion_on` | The `CurrencyConverter` in force on `day` (the rule is in its docstring), None without any. |
| `convert` | `amount` of this currency in currency `target`, through IDR at the rates in force on `day`. |
| `named` | The currency for `symbol` (trimmed, upper case), made on first use; None if blank. |
| `prefetched_conversions` | The `Prefetch` for `latest_conversion`: every rate, latest day first and the ERP one first within it. |
| `to_idr` | `amount` of this currency in IDR at the rate in force on `day`. |

##### `conversion_on`

```python
def conversion_on(day)
```

The `CurrencyConverter` in force on `day` (the rule is in its docstring), None without any.

##### `convert`

```python
def convert(amount, target, day)
```

`amount` of this currency in currency `target`, through IDR at the rates in force on `day`.

None when either side lacks a rate, for the same reason as `to_idr`.

##### `named`

```python
def named(symbol)
```

The currency for `symbol` (trimmed, upper case), made on first use; None if blank.

##### `prefetched_conversions`

```python
def prefetched_conversions()
```

The `Prefetch` for `latest_conversion`: every rate, latest day first and the ERP one first within it.

##### `to_idr`

```python
def to_idr(amount, day)
```

`amount` of this currency in IDR at the rate in force on `day`.

None when a foreign currency has no rate at all. Callers decide what
to show; passing the foreign amount through as rupiah would look like
a real figure.

### `class currency.models.CurrencyConverter`

```python
class CurrencyConverter
```

**Bases:** `models.Model`

A rate to IDR on a day. A day may hold several: one per distinct value, whoever gave it.

The rate of a day is the last one dated on or before it, in every app and every reader (`currency.rates.RateBook`
in memory, `Currency.conversion_on` for one row, `currency.sql.idr_amount` in a query). Bank Indonesia publishes on
working days only, so a Saturday, a Sunday or a holiday takes the rate of the working day before it, even when the
next working day's is already stored: that one did not exist on the day. A currency with no rate on or before the
day takes its first rate after it, so it is not left without one. Of the rates on the date chosen, the one ERP gave
comes first (it has a `CurrencyConverterSource`), then the oldest row; which one is decided where it is read, not
stored. A row without a source is one a person typed, or `import_cashflow` or `fetch_bi_rates` fetched.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `LIMIT` | - | - |
| `QUANTUM` | - | - |
| `currency` | - | - |
| `date` | - | - |
| `objects` | - | - |
| `value_to_idr` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `covered` | The ``(currency id, day)`` pairs of ``currency_ids`` from ``first`` to ``last`` that have a rate, from any |
| `erp_first` | ``queryset`` ordered by date, and within a day the rate ERP gave first, then the oldest row. |
| `fill_from_source` | Record the rate each source row gave, one rate row per distinct (currency, day, value). |
| `storable` | ``rate`` rounded to what `value_to_idr` holds; None when it cannot hold it. |

##### `covered`

```python
def covered(currency_ids, first, last)
```

The ``(currency id, day)`` pairs of ``currency_ids`` from ``first`` to ``last`` that have a rate, from any
source: what a fetch of rates leaves alone (`bi_fetch.days_to_ask` and `store_rates`, `import_cashflow`).

##### `erp_first`

```python
def erp_first(queryset, *, latest_first=False)
```

``queryset`` ordered by date, and within a day the rate ERP gave first, then the oldest row.

``latest_first`` orders the dates descending (the day on or before one asked). Every reader of
the rates orders this way, in Python (`currency.rates.load_rates`) and in SQL
(`currency.sql.idr_amount`) alike, so the rate of a day is the same wherever it is read.

##### `fill_from_source`

```python
def fill_from_source(source_table, observations, dry_run=False)
```

Record the rate each source row gave, one rate row per distinct (currency, day, value).

``observations`` is ``[(currency_id, day, rate, source_id), ...]``: the rate that source row
(an ERP payment) carries and the day it applies to. A rate already stored for that currency,
day and value is shared, not duplicated, and a source row whose rate changed is moved to the
rate it gives now. Nothing a person typed is touched: rows without a source stay as they are,
and a rate row is never deleted here, so one left with no source falls back to being an
ordinary rate.

Returns ``(rate rows added, days whose source rows disagree)``; a dry run counts without writing.

##### `storable`

```python
def storable(rate)
```

``rate`` rounded to what `value_to_idr` holds; None when it cannot hold it.

A zero rate turns every amount into zero, and one past the column's
range is refused by the database: both are better as "no rate".

### `class currency.models.CurrencyConverterSource`

```python
class CurrencyConverterSource
```

**Bases:** `ERPSourceBase`

The ERP row a `CurrencyConverter` rate was read from, for ETL that runs again and again.

A rate with a row here came from ERP, and a lookup takes it before one that came from anywhere
else on the same day (`CurrencyConverter.erp_first`). A rate **without** one was typed by a
person or fetched by `import_cashflow` or `fetch_bi_rates`, and the ETL never writes it.

A ForeignKey, not a OneToOne: payments of one day that carry the same rate share one rate row, so
a rate row has as many sources as payments gave it. And a payment may give a rate on more than one
day, because the ETLs that read it take different days (the cash flow ETL the day of the entry, the
AP ETL the day treasury received it). What a rerun keeps is one rate per payment **per day**: a
constraint cannot say that (the day is on the rate row), so `CurrencyConverter.fill_from_source`
keeps it, moving the source row of a payment whose rate for that day changed.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `converter` | - | - |

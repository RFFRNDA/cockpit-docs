# CurrencyConverter

A rate to IDR on a day. A day may hold several: one per distinct value, whoever gave it.

## Definition

- **Type:** Class
- **Namespace:** `currency.models`
- **Bases:** `models.Model`

```python
class CurrencyConverter
```

## Remarks

The rate of a day is the last one dated on or before it, in every app and every reader (`currency.rates.RateBook`
in memory, `Currency.conversion_on` for one row, `currency.sql.idr_amount` in a query). Bank Indonesia publishes on
working days only, so a Saturday, a Sunday or a holiday takes the rate of the working day before it, even when the
next working day's is already stored: that one did not exist on the day. A currency with no rate on or before the
day takes its first rate after it, so it is not left without one. Of the rates on the date chosen, the one ERP gave
comes first (it has a `CurrencyConverterSource`), then the oldest row; which one is decided where it is read, not
stored. A row without a source is one a person typed, or `import_cashflow` or `fetch_bi_rates` fetched.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [currency](attributes/currency.md) | ForeignKey (`CASCADE`) ke `Currency` pemilik catatan nilai tukar ini. |
| [date](attributes/date.md) | DateField tanggal berlakunya nilai kurs terhadap IDR. |
| [LIMIT](attributes/LIMIT.md) | Batas atas eksklusif (`Decimal(10) ** 11`) bagi nilai kurs yang dapat disimpan pada `value_to_idr`. |
| [objects](attributes/objects.md) | Manager default `CurrencyConverter` berbasis `GuardedQuerySet`. |
| [QUANTUM](attributes/QUANTUM.md) | Konstanta presisi empat angka desimal (`Decimal('0.0001')`) untuk pembulatan kurs `storable`. |
| [value_to_idr](attributes/value_to_idr.md) | DecimalField nilai tukar 1 unit mata uang ke IDR (`max_digits=15`, `decimal_places=4`). |

## Methods

| Method | Description |
| :--- | :--- |
| [covered](methods/covered.md) | The ``(currency id, day)`` pairs of ``currency_ids`` from ``first`` to ``last`` that have a rate, from any source: what a fetch of rates leaves alone (`bi_fetch.days_to_ask` and `store_rates`, `import_cashflow`). |
| [erp_first](methods/erp_first.md) | ``queryset`` ordered by date, and within a day the rate ERP gave first, then the oldest row. |
| [fill_from_source](methods/fill_from_source.md) | Record the rate each source row gave, one rate row per distinct (currency, day, value). |
| [storable](methods/storable.md) | ``rate`` rounded to what `value_to_idr` holds; None when it cannot hold it. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi nama tabel `finance_currencyconverter` serta unique constraint pada `currency`, `date`, dan `value_to_idr`. |

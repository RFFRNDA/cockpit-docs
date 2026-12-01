# CurrencyConverterSource

The ERP row a `CurrencyConverter` rate was read from, for ETL that runs again and again.

## Definition

- **Type:** Class
- **Namespace:** `currency.models`
- **Bases:** `ERPSourceBase`

```python
class CurrencyConverterSource
```

## Remarks

A rate with a row here came from ERP, and a lookup takes it before one that came from anywhere
else on the same day (`CurrencyConverter.erp_first`). A rate **without** one was typed by a
person or fetched by `import_cashflow` or `fetch_bi_rates`, and the ETL never writes it.

A ForeignKey, not a OneToOne: payments of one day that carry the same rate share one rate row, so
a rate row has as many sources as payments gave it. And a payment may give a rate on more than one
day, because the ETLs that read it take different days (the cash flow ETL the day of the entry, the
AP ETL the day treasury received it). What a rerun keeps is one rate per payment **per day**: a
constraint cannot say that (the day is on the rate row), so `CurrencyConverter.fill_from_source`
keeps it, moving the source row of a payment whose rate for that day changed.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [converter](attributes/converter.md) | ForeignKey (`CASCADE`) ke `CurrencyConverter` yang bersumber dari baris pembayaran ERP ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada kombinasi `converter`, `source_table`, dan `source_id`. |

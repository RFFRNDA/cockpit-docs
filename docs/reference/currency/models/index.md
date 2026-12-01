# currency.models

Currencies and their rate to IDR, for every app that needs an IDR figure.

## Definition

- **Type:** Module
- **Module:** Currency
- **Namespace:** `currency.models`

## Remarks

finance was the first user and created the tables, so they keep finance's
table names (`db_table`): moving the models here changed no database object.
finance and account_payable both point here; neither imports the other for a
rate.

## Classes

| Class | Description |
| :--- | :--- |
| [Currency](classes/Currency/index.md) | Model master mata uang dengan method pencarian nama dan konversi ke IDR maupun antar mata uang. |
| [CurrencyConverter](classes/CurrencyConverter/index.md) | A rate to IDR on a day. A day may hold several: one per distinct value, whoever gave it. |
| [CurrencyConverterSource](classes/CurrencyConverterSource/index.md) | The ERP row a `CurrencyConverter` rate was read from, for ETL that runs again and again. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [rates_added](attributes/rates_added.md) | Signal Django yang dipancarkan setelah `CurrencyConverter.fill_from_source` menambah atau memindahkan baris kurs. |

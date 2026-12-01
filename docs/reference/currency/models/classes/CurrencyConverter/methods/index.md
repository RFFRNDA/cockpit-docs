# Methods (CurrencyConverter)

| Method | Description |
| :--- | :--- |
| [covered](covered.md) | The ``(currency id, day)`` pairs of ``currency_ids`` from ``first`` to ``last`` that have a rate, from any source: what a fetch of rates leaves alone (`bi_fetch.days_to_ask` and `store_rates`, `import_cashflow`). |
| [erp_first](erp_first.md) | ``queryset`` ordered by date, and within a day the rate ERP gave first, then the oldest row. |
| [fill_from_source](fill_from_source.md) | Record the rate each source row gave, one rate row per distinct (currency, day, value). |
| [storable](storable.md) | ``rate`` rounded to what `value_to_idr` holds; None when it cannot hold it. |

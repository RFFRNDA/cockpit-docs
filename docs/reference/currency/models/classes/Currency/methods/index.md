# Methods (Currency)

| Method | Description |
| :--- | :--- |
| [conversion_on](conversion_on.md) | The `CurrencyConverter` in force on `day` (the rule is in its docstring), None without any. |
| [convert](convert.md) | `amount` of this currency in currency `target`, through IDR at the rates in force on `day`. |
| [named](named.md) | The currency for `symbol` (trimmed, upper case), made on first use; None if blank. |
| [prefetched_conversions](prefetched_conversions.md) | The `Prefetch` for `latest_conversion`: every rate, latest day first and the ERP one first within it. |
| [to_idr](to_idr.md) | `amount` of this currency in IDR at the rate in force on `day`. |

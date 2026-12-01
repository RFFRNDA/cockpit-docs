# Currency

Model master mata uang dengan method pencarian nama dan konversi ke IDR maupun antar mata uang.

## Definition

- **Type:** Class
- **Namespace:** `currency.models`
- **Bases:** `models.Model`

```python
class Currency
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [latest_conversion](attributes/latest_conversion.md) | The rate of the latest date; of that date's rates, the one ERP gave (`CurrencyConverter.erp_first`). |
| [latest_value_to_idr](attributes/latest_value_to_idr.md) | Property yang mengembalikan angka kurs ke IDR dari `latest_conversion`, atau `None` jika belum ada kurs. |
| [objects](attributes/objects.md) | Manager default `Currency` berbasis `GuardedQuerySet`. |
| [remark](attributes/remark.md) | TextField opsional catatan atau keterangan tambahan untuk mata uang. |
| [symbol](attributes/symbol.md) | CharField unik kode simbol mata uang (maksimal 10 karakter). |

## Methods

| Method | Description |
| :--- | :--- |
| [conversion_on](methods/conversion_on.md) | The `CurrencyConverter` in force on `day` (the rule is in its docstring), None without any. |
| [convert](methods/convert.md) | `amount` of this currency in currency `target`, through IDR at the rates in force on `day`. |
| [named](methods/named.md) | The currency for `symbol` (trimmed, upper case), made on first use; None if blank. |
| [prefetched_conversions](methods/prefetched_conversions.md) | The `Prefetch` for `latest_conversion`: every rate, latest day first and the ERP one first within it. |
| [to_idr](methods/to_idr.md) | `amount` of this currency in IDR at the rate in force on `day`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `Currency` yang mempertahankan nama tabel database `finance_currency`. |

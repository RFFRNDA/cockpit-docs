# latest_conversion

The rate of the latest date; of that date's rates, the one ERP gave (`CurrencyConverter.erp_first`).

## Definition

- **Type:** Attribute
- **Namespace:** `currency.models`
- **Class:** `Currency`

## Remarks

A list that shows many currencies prefetches `conversions` with `prefetched_conversions`, which
orders them so that the first is this one, and no query is made per currency.

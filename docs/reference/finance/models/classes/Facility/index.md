# Facility

A credit line the company holds with a lender in one currency, named as Treasury calls it (`Mandiri KMK`).

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `CaseInsensitiveName`, `models.Model`

```python
class Facility
```

## Remarks

The name and the currency together are the facility: "BTN" in IDR and "BTN" in USD are two facilities, each with a
limit of its own, and two names that differ only by case are one name (`facility_name_currency_unique_ci`). What the
line allows on a date is a `FacilityLimit` row, in this currency. A lender's limit shared by several currencies is
written as one facility per currency; nothing here adds amounts of different currencies or converts them.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [currency](attributes/currency.md) | ForeignKey (`PROTECT`) ke `Currency` untuk mata uang fasilitas kredit. |
| [is_idr](attributes/is_idr.md) | Property boolean yang bernilai `True` jika mata uang fasilitas ini adalah IDR. |
| [label](attributes/label.md) | The facility as every list and message names it, since two may share a name: `BTN IDR`. |
| [name](attributes/name.md) | CharField nama fasilitas kredit sebagaimana dicatat Treasury. |

## Methods

| Method | Description |
| :--- | :--- |
| [find](methods/find.md) | The facility `name` stands for in `currency` (any case, any spacing), or None. Makes nothing. |
| [label_in_sql](methods/label_in_sql.md) | `label` as a query writes it, for a facility reached through `prefix` (`'payment_method__facility_payment__facility__'`). |
| [named](methods/named.md) | The facility `name` stands for in `currency`, made when there is none; None for a blank name. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint case-insensitive pada kombinasi `Lower('name')` dan `currency`. |

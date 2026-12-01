# Total

The facilities of one currency added up: `used` and `remaining` of those that are worked out, and how many of the`facilities` those are (`counted`). Both are None when none is.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage`
- **Bases:** `NamedTuple`

```python
class Total
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [counted](attributes/counted.md) | Jumlah fasilitas dalam mata uang terkait yang penggunaan limitnya berhasil dihitung. |
| [facilities](attributes/facilities.md) | Jumlah total fasilitas yang termasuk dalam agregasi mata uang terkait. |
| [remaining](attributes/remaining.md) | Total sisa batas limit gabungan dari seluruh fasilitas yang berhasil dihitung, atau None bila tidak ada yang terhitung. |
| [used](attributes/used.md) | Total penggunaan limit gabungan dari seluruh fasilitas yang berhasil dihitung, atau None bila tidak ada yang terhitung. |

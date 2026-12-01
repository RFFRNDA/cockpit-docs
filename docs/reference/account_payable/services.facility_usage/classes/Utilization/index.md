# Utilization

The limit row in force for a facility and what is used of it: what a page draws of one facility.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage`
- **Bases:** `NamedTuple`

```python
class Utilization
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [facility](attributes/facility.md) | Properti yang mengembalikan instance `finance.Facility` dari baris limit `row`. |
| [remaining](attributes/remaining.md) | What is left of the limit, as `Used.remaining` says. |
| [row](attributes/row.md) | Instance `finance.FacilityLimit` yang sedang berlaku pada tanggal acuan. |
| [used](attributes/used.md) | Instance `Used` yang merangkum pemakaian limit fasilitas pada tanggal acuan. |

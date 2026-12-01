# FacilityCollateral

What the lender holds against the whole of `facility`, and until when: a facility with collateral, as opposed to one that is only a limit.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class FacilityCollateral
```

## Remarks

A facility without a row is the plain kind (`FacilityLimit` alone), not one with a gap. The row sits beside the
facility so that the facility, which every document is drawn on, gains no column for one kind of line, and a kind
that turns out wrong is dropped by deleting this table. It is the collateral of the line; the cash blocked for one LC
is `account_payable.InstrumentTerms.collateral`, another fact at another level.

Built on the developer's request of 10 Nov 2026, before any rule reads it: the page shows it and nothing else does.

DEBT: `amount` is a figure in the currency of the facility, read from the columns Treasury asked for (Collateral,
Expiry Date); no one has said whether a facility's collateral is a sum or a description of an asset. Treasury saying
which removes it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | DecimalField nilai agunan fasilitas kredit dengan validasi tidak negatif. |
| [expiry_date](attributes/expiry_date.md) | DateField opsional tanggal kedaluwarsa agunan fasilitas. |
| [facility](attributes/facility.md) | OneToOneField (`CASCADE`) ke `Facility` yang memiliki agunan ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi check constraint agar `amount` tidak bernilai negatif. |

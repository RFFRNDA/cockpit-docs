# FacilityUsageList

What the bank says its documents (SKBDN, bank guarantees) draw on a facility, as of a day: the recap Treasury receives from the Biro Fasilitas Bank, kept whole as it was uploaded. Whoever uploads it may not know the facility, so it can be left out.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `BankSnapshot`

```python
class FacilityUsageList
```

## Remarks

Apart from `ObligoList` because the newest list of a facility stands (`standing_on`): one list for both kinds of
line would let today's Obligo paste hide yesterday's SKBDN list of the same facility. Its lines are documents, each
with the stages of its UPAS; whether a document matches an AP is read when the page is drawn and stored nowhere.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [KIND](attributes/KIND.md) | Konstanta label jenis daftar (`'Facility usage'`) untuk representasi teks `FacilityUsageList`. |

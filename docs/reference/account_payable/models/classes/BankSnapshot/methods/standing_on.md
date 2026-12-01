# standing_on

The list that stands for each facility on `day` (today): its newest dated no later than `day`, the latest`as_of` and on that day the highest `id`. A facility whose lists are all dated after `day` has none yet.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `BankSnapshot`

```python
def standing_on(day=None)
```

## Remarks

A list with no line says nothing about what the bank is owed, so it neither stands nor replaces an older list:
deleting the last line of a list leaves the list for its own delete, and the older list stands again.

The one place that says which list stands, as `OpeningBalance.standing_on` does for balances and`FacilityLimit.standing_in` for limits; whatever reads the lists for what is wrong with them reads these and no
other, since a list that was replaced is no longer what the bank says the company owes, and one dated ahead is
not yet.

Three readers do not use it: the SCF mark of an AP (`services.scf`, `marks` and `would_lose`) and what a facility
has used (`services.facility_usage`) need the lists a newer one replaced, and the count of lists with no facility
(`services.facility_usage.without_facility`) counts every one of them; see there.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `day` | - | `None` |

# Classes (account_payable.services.facility_usage)

| Class | Description |
| :--- | :--- |
| [Total](Total/index.md) | The facilities of one currency added up: `used` and `remaining` of those that are worked out, and how many of the`facilities` those are (`counted`). Both are None when none is. |
| [Use](Use/index.md) | One document or BTD that the bank lists under a facility. |
| [Used](Used/index.md) | What a facility has used on a day: `amount`, or None with the `reason` it is not worked out, and how many of the`Use`s that hold the limit have no amount, so are not in it. `as_of` is the day of the newest list that was read, None where it is not known (`used` reads no list). |
| [Utilization](Utilization/index.md) | The limit row in force for a facility and what is used of it: what a page draws of one facility. |

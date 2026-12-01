# Functions (account_payable.services.facility_usage)

| Function | Description |
| :--- | :--- |
| [total](total.md) | The `Total` of `utilizations`, one for each facility of one currency. |
| [used](used.md) | The `Used` of a facility on `day` under the rule `restoration`, from its `uses` (those the lists dated no later than`day` give). Reads nothing: the database is read by `used_by_facility`. |
| [used_by_facility](used_by_facility.md) | `{facility id: Utilization}` on `day` for the facilities that have a limit in force on it, `rows` being the`FacilityLimit` rows, newest first, of which `FacilityLimit.standing_in` picks those. |
| [without_facility](without_facility.md) | `{kind of list: how many}` of the bank lists dated no later than `day` that name no facility, for the kinds that have any. They take nothing from the limit of any facility. |

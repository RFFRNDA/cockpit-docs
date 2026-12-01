# Functions (account_payable.services.facility_usage_import)

| Function | Description |
| :--- | :--- |
| [import_recap](import_recap.md) | Read the `.xlsx` `source` and save it as the recap of `facility` as of `as_of` (a day that is not after today); returns what happened, `result.errors` holding `(Excel row or None, why)` for each problem, and nothing is saved then. |
| [save](save.md) | The list of `facility` as of `as_of` with `documents` (`DocumentRead`s), or nothing: a document whose project is not known, or whose beneficiary no vendor can be made of, goes into `result.errors` and rolls the whole list back, the vendors made for the documents before it included. |

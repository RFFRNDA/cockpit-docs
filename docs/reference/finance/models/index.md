# finance.models

## Definition

- **Type:** Module
- **Module:** Finance
- **Namespace:** `finance.models`

## Classes

| Class | Description |
| :--- | :--- |
| [CaseInsensitiveName](classes/CaseInsensitiveName/index.md) | The lookup of a model whose `name` Treasury types and that name is its identity: any case and any spacing is the same row. The model declares `name` and a unique constraint on its lower-cased name; this is the part that reads it. A name is kept with one space between words whoever saves it, the admin included, so what `find` looks for is what is stored. |
| [CashFlowEntry](classes/CashFlowEntry/index.md) | - |
| [CashFlowEntryOverride](classes/CashFlowEntryOverride/index.md) | Keputusan manusia yang menimpa satu kolom hasil ETL, ditempel ulang tiap run. |
| [CashFlowEntrySource](classes/CashFlowEntrySource/index.md) | Asal satu `CashFlowEntry` di sistem luar, untuk ETL yang dijalankan berulang. |
| [CashFlowImportRow](classes/CashFlowImportRow/index.md) | The import file row a `CashFlowEntry` was made from: the identity `import_cashflow` matches on. |
| [CashFlowKind](classes/CashFlowKind/index.md) | A kind of cash movement that the matrix reports apart from ordinary cash flow. |
| [CenterData](classes/CenterData/index.md) | One center: a KPB, the placeholder center, or a code an Excel file named. |
| [Facility](classes/Facility/index.md) | A credit line the company holds with a lender in one currency, named as Treasury calls it (`Mandiri KMK`). |
| [FacilityCollateral](classes/FacilityCollateral/index.md) | What the lender holds against the whole of `facility`, and until when: a facility with collateral, as opposed to one that is only a limit. |
| [FacilityLimit](classes/FacilityLimit/index.md) | What Treasury wrote down about `facility` from `date`, in the currency of the facility: the most the company may draw (`amount`) and the rule for when a used part of it comes back (`restoration`). |
| [FundSource](classes/FundSource/index.md) | A pot of money Treasury names and counts every day (`Kas BNI`, a project's account, `Sisa Bidding`). |
| [OpeningBalance](classes/OpeningBalance/index.md) | The cash a fund source holds in one currency at the start of `date`, as Treasury wrote it down. |
| [Project](classes/Project/index.md) | A project, one row per project code: what the ERP says about it and what Treasury decided. |
| [Restoration](classes/Restoration/index.md) | When the used part of a facility's limit becomes available again (`FacilityLimit.restoration`). |

## Functions

| Function | Description |
| :--- | :--- |
| [displayed_code](functions/displayed_code.md) | Kode center dalam bentuk yang dibaca orang: huruf besar. |
| [with_display_columns](functions/with_display_columns.md) | Queryset center yang membawa ketiga kolom ``display_*`` sebagai kolom SQL. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DISPLAY_CODE](attributes/DISPLAY_CODE.md) | - |
| [DISPLAY_DESCRIPTION](attributes/DISPLAY_DESCRIPTION.md) | - |
| [DISPLAY_NAME](attributes/DISPLAY_NAME.md) | - |
| [logger](attributes/logger.md) | - |
| [LOOKALIKE_SCORE](attributes/LOOKALIKE_SCORE.md) | - |
| [LOOKALIKE_TICK](attributes/LOOKALIKE_TICK.md) | - |

# account_payable.services.facility_usage_import

The recap of SKBDN and bank guarantees from the Biro Fasilitas Bank, read from a `.xlsx` and saved whole or not at all.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.facility_usage_import`

## Remarks

The file holds one or two sheets, told apart by their column headings and not by their names: the sheet with `Status UPAS`
lists the documents still outstanding, the sheet with `Tanggal Pelunasan` the stages already repaid. One document takes
several rows, one for each stage of its UPAS, and the cells that say what the document is are merged down its block, so
they read empty on the rows after the first (`ship_monitor.excel.read_shapes` fills them). A number that is on both sheets
is one document, with the stages of both.

The newest list of a facility stands (`FacilityUsageList.standing_on`), so a list saved without the rows that could not be
read would hide them from whoever reads the facility: one unreadable row saves nothing, and the errors name the sheet and
the row of the file. What the bank's own file counts from the dates (`Jumlah Hari UPAS`, `Day left`, `Jangka Waktu SKBDN`)
is not read, and the result says how many cells of it were filled. A row is written one by one, so the audit log holds the
list and each document. Nothing here matches a document to an AP: that is read when the page is drawn.

## Classes

| Class | Description |
| :--- | :--- |
| [DocumentRead](classes/DocumentRead/index.md) | A document as its rows say it: the cells of its block, the stages of every row of it, and where it first stands. |
| [RecapResult](classes/RecapResult/index.md) | What `import_recap` did: the list it wrote (None when it wrote nothing), the counts, and what it did not read. |
| [StageRead](classes/StageRead/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [import_recap](functions/import_recap.md) | Read the `.xlsx` `source` and save it as the recap of `facility` as of `as_of` (a day that is not after today); returns what happened, `result.errors` holding `(Excel row or None, why)` for each problem, and nothing is saved then. |
| [save](functions/save.md) | The list of `facility` as of `as_of` with `documents` (`DocumentRead`s), or nothing: a document whose project is not known, or whose beneficiary no vendor can be made of, goes into `result.errors` and rolls the whole list back, the vendors made for the documents before it included. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [COLUMNS](attributes/COLUMNS.md) | - |
| [COUNTED](attributes/COUNTED.md) | - |
| [DOCUMENT_FIELDS](attributes/DOCUMENT_FIELDS.md) | - |
| [EMPTY_COST](attributes/EMPTY_COST.md) | - |
| [FILL_DOWN](attributes/FILL_DOWN.md) | - |
| [GUARANTEES](attributes/GUARANTEES.md) | - |
| [HEADINGS](attributes/HEADINGS.md) | - |
| [LONGEST_NAME](attributes/LONGEST_NAME.md) | - |
| [LONGEST_NUMBER](attributes/LONGEST_NUMBER.md) | - |
| [LONGEST_PRODUCT](attributes/LONGEST_PRODUCT.md) | - |
| [LONGEST_STATUS](attributes/LONGEST_STATUS.md) | - |
| [RUPIAH](attributes/RUPIAH.md) | - |
| [SHAPES](attributes/SHAPES.md) | - |

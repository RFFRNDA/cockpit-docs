# account_payable.services.table_import

What every Excel import of this app does the same way: read the sheet, number its rows, keep all of it or none.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.table_import`

## Remarks

`instrument_import` (LC/SKBDN payables) and `batch_import` (payment numbers into a batch) differ in what a row
means, not in how a file is read or in how a failure is reported. A row error is `(Excel row, message)`, the row
being None for a problem with the file as a whole.

## Classes

| Class | Description |
| :--- | :--- |
| [TableResult](classes/TableResult/index.md) | Dataclass dasar hasil pembacaan atau impor tabel yang menampung daftar pasangan `(baris, pesan error)`. |

## Functions

| Function | Description |
| :--- | :--- |
| [all_or_nothing](functions/all_or_nothing.md) | A transaction that is rolled back when `result.errors` holds anything by the time the block ends. |
| [read_rows](functions/read_rows.md) | `[(Excel row, {column: cell})]` of the non-blank rows below the header; None when the file cannot be used. |
| [text](functions/text.md) | Mengubah nilai sel menjadi string yang dipangkas spasi ujungnya, atau string kosong jika bernilai `None`. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [logger](attributes/logger.md) | Instance logger modul `account_payable.services.table_import` untuk mencatat pengecualian saat workbook tidak dapat dibaca. |

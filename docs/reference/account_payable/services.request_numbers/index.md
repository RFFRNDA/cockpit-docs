# account_payable.services.request_numbers

Whole numbers read from request text (a page number, an id), shared by the pages that take them from an address.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.request_numbers`

## Functions

| Function | Description |
| :--- | :--- |
| [whole_number](functions/whole_number.md) | `text` as an int when it is 1 to `MAX_NUMBER_DIGITS` ASCII digits, else None. |
| [whole_numbers](functions/whole_numbers.md) | The comma-separated parts of `text` (a list of ids in one field) as a set of ints; None stands in for a part that is no number. Blank parts are skipped. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [MAX_NUMBER_DIGITS](attributes/MAX_NUMBER_DIGITS.md) | Batas maksimum panjang digit ASCII (`18`) yang diterima oleh `whole_number` saat mem-parsing angka bulat dari request. |

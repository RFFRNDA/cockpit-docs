# account_payable.services.btd_ver

The BTD/VER number inside a Check No: what vendors and other divisions quote when they ask about a payment.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.btd_ver`

## Remarks

Treasury types the Check No as free text (project code, the BTD/VER number, contract, PO, in that rough
order), so the number is read out of it and nothing is stored: a stored copy could go stale.

## Functions

| Function | Description |
| :--- | :--- |
| [btd_key](functions/btd_key.md) | One spelling of a BTD/VER number: sequence without leading zeros, two-digit month, two-digit year (`N/VER/MM/YY`). |
| [btd_keys](functions/btd_keys.md) | The BTD numbers written in `text`, each BTD once whatever its spelling (`btd_key`), in the order written. The one reader of the Obligo lists, of the Check No it is compared with and of the AP's SCF mark. |
| [btd_ver_numbers](functions/btd_ver_numbers.md) | The BTD/VER numbers written in `text`, upper-cased, each once, in the order written. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BTD_VER](attributes/BTD_VER.md) | Pola regex terkompilasi untuk mencocokkan nomor BTD/VER berformat `N/VER/MM/YY` dalam teks Check No. |
| [MONTH](attributes/MONTH.md) | Sub-pola regex untuk bagian bulan pada nomor BTD/VER berupa dua digit angka atau angka Romawi `I` hingga `XII`. |

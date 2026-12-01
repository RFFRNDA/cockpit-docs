# Btd

A BTD number as the bank's Obligo list quotes it, kept once however it is spelled.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class Btd
```

## Remarks

`number` is the folded spelling (`btd_key`), so `0012/VER/VIII/2026` and `12/VER/08/26` are one row. Rows are made
on first use (`named`), never by migration.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [number](attributes/number.md) | Nomor BTD dalam ejaan ternormalisasi unik (`btd_key`) sebagai identitas bersama baris Obligo. |

## Methods

| Method | Description |
| :--- | :--- |
| [drop_unused](methods/drop_unused.md) | Delete, of the numbers `pks`, those no line has any more: what a deleted line or list leaves behind. Only the numbers the deleted lines had, so a number another paste has just read is not swept from under it. A number is made again the moment a line names it, so nothing is lost by it. |
| [named](methods/named.md) | Method kelas untuk mencari atau membuat baris `Btd` dari teks nomor BTD yang dinormalisasi via `btd_key`. |

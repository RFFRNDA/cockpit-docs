# Problem

One reason a number was not added (a race for an installment, or a list that is empty or too long, has no row).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.batch_import`

```python
class Problem(row: int | None, number: str, code: str, entry: int | None = None, reason: str = '')
```

## Remarks

`number` is the payment number the row carries and `entry` the AP its payment belongs to, when it has one.`reason` is why the sync holds the payment (`HeldErpPayment.reason`) when `code` is 'held'.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode string alasan gagalnya penambahan nomor pembayaran atau keseluruhan daftar. |
| [entry](attributes/entry.md) | ID `APEntry` pemilik pembayaran terkait apabila nomor ditemukan pada sebuah AP. |
| [number](attributes/number.md) | Nomor pembayaran yang mengalami kendala (kosong untuk error keseluruhan daftar). |
| [reason](attributes/reason.md) | Kode alasan penahanan `HeldErpPayment.reason` apabila `code` bernilai `'held'`. |
| [row](attributes/row.md) | Nomor baris 1-based asal masalah, atau None jika kendala berlaku untuk seluruh daftar. |

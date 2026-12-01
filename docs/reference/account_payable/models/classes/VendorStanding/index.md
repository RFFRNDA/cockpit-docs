# VendorStanding

What a vendor's invoices (its APs that are open or paid) stand at: how many of each, and three sums in rupiah.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`

```python
class VendorStanding(paid_count: int, open_count: int, total: Decimal, paid: Decimal, remaining: Decimal, no_rate: int)
```

## Remarks

`total` is what the invoices come to, `paid` what has gone out on them and `remaining` what is left; the last two
are the columns of an AP list (`with_idr_progress`), so a vendor reads what its own APs add up to. `no_rate` is how
many of the invoices have no rate to rupiah and are in none of the three.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [no_rate](attributes/no_rate.md) | Jumlah AP vendor berstatus open atau paid yang tidak memiliki kurs ke rupiah dan tidak masuk ketiga total. |
| [open_count](attributes/open_count.md) | Jumlah `APEntry` berstatus open milik vendor. |
| [paid](attributes/paid.md) | Total nominal dalam rupiah yang sudah dibayarkan atas AP berstatus open dan paid milik vendor. |
| [paid_count](attributes/paid_count.md) | Jumlah `APEntry` berstatus paid milik vendor. |
| [remaining](attributes/remaining.md) | Total sisa nominal dalam rupiah yang masih harus dibayar atas AP open dan paid milik vendor. |
| [total](attributes/total.md) | Total nilai tagihan awal dalam rupiah dari seluruh AP berstatus open dan paid milik vendor. |

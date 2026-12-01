# Attributes (VendorStanding)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [no_rate](no_rate.md) | `int` | Jumlah AP vendor berstatus open atau paid yang tidak memiliki kurs ke rupiah dan tidak masuk ketiga total. |
| [open_count](open_count.md) | `int` | Jumlah `APEntry` berstatus open milik vendor. |
| [paid](paid.md) | `Decimal` | Total nominal dalam rupiah yang sudah dibayarkan atas AP berstatus open dan paid milik vendor. |
| [paid_count](paid_count.md) | `int` | Jumlah `APEntry` berstatus paid milik vendor. |
| [remaining](remaining.md) | `Decimal` | Total sisa nominal dalam rupiah yang masih harus dibayar atas AP open dan paid milik vendor. |
| [total](total.md) | `Decimal` | Total nilai tagihan awal dalam rupiah dari seluruh AP berstatus open dan paid milik vendor. |

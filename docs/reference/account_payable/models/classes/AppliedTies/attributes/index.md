# Attributes (AppliedTies)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [covered](covered.md) | `int` | Jumlah installment tambahan yang ikut dilunasi oleh kelebihan nominal pembayaran berstatus posted. |
| [resize](resize.md) | `str` | Kode status hasil penyesuaian ukuran installment sisa (`RESIZED`, `REMAINDER`, atau salah satu `RESIZE_*`). |
| [resized_to](resized_to.md) | `Decimal \| None` | Nominal baru installment sisa yang disesuaikan atau dibuat, atau None jika ukuran tidak diubah. |
| [tied](tied.md) | `int` | Jumlah pasangan pembayaran dan installment baru yang berhasil ditautkan dalam satu pemanggilan `apply_ties`. |

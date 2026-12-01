# Attributes (VendorErpCode)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | - | Kode `receiver_id` vendor dari dokumen pembayaran ERP. |
| [mark](mark.md) | - | `'AD'` or `'AS'` when the code ends so, else `''`. The ending itself; `mark_label` is the reading of it, which Treasury gives as "usually" right (21 Oct 2026) and the legend says so. |
| [mark_label](mark_label.md) | - | What the badge of a payment says for its `mark`: Goods or Services, '' when the code ends in neither. |
| [MARKS](MARKS.md) | - | Tuple akhiran kode (`'AD'`, `'AS'`) yang dipakai untuk mengenali indikasi transaksi barang atau jasa. |
| [vendor](vendor.md) | - | Relasi foreign key ke `Vendor` yang tercatat memegang kode ERP ini. |

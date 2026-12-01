# VendorErpCode

A code ERP gave this vendor on a payment (`account_payment.receiver_id`). Metadata, never a key.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class VendorErpCode
```

## Remarks

A vendor holds none, one or several, and one code may sit on two vendors: of the partners paid, 31 of 1,746
carry two codes or more and 35 of 1,721 codes sit on two partners or more (ERP, 20 Oct 2026). What the code
means in ERP is not confirmed, so `vendor_matching.resolve_vendor` never finds a vendor by it.

The payments that carried the code point back here (`ErpPayment.vendor_code`), so a vendor's codes are read from
this table and the code of a payment from the payment, with no scan of one to answer the other.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode `receiver_id` vendor dari dokumen pembayaran ERP. |
| [mark](attributes/mark.md) | `'AD'` or `'AS'` when the code ends so, else `''`. The ending itself; `mark_label` is the reading of it, which Treasury gives as "usually" right (21 Oct 2026) and the legend says so. |
| [mark_label](attributes/mark_label.md) | What the badge of a payment says for its `mark`: Goods or Services, '' when the code ends in neither. |
| [MARKS](attributes/MARKS.md) | Tuple akhiran kode (`'AD'`, `'AS'`) yang dipakai untuk mengenali indikasi transaksi barang atau jasa. |
| [vendor](attributes/vendor.md) | Relasi foreign key ke `Vendor` yang tercatat memegang kode ERP ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `VendorErpCode` untuk pengurutan kode, keunikan `(vendor, code)`, dan constraint kode non-kosong. |

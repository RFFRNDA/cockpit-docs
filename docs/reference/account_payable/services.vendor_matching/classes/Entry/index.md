# Entry

What a caller gives `resolve_vendor` to tell a vendor, as `VendorBook.load` is given it for a whole run.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.vendor_matching`
- **Bases:** `NamedTuple`

```python
class Entry
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode vendor ERP (`receiver_id`) yang menyertai baris masukan, jika ada. |
| [is_vendor](attributes/is_vendor.md) | Penanda boolean opsional untuk menimpa aturan deteksi nama PT/CV bila status vendor sudah diketahui pemanggil. |
| [name](attributes/name.md) | Nama vendor atau pihak penerima dari ERP maupun file impor. |
| [partner_id](attributes/partner_id.md) | ID `res_partner` di ERP bila data berasal dari sync ERP. |
| [tax_number](attributes/tax_number.md) | Nilai NPWP mentah milik partner ERP yang dibawa ke pencocokan vendor. |

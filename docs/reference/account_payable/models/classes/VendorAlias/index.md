# VendorAlias

A name a vendor goes by, so the next file row or ERP payment naming it finds the same vendor.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class VendorAlias
```

## Remarks

`key` is the name as `document_key` reads a number: letters and digits only, lowercased, so "PT. Abc" and
"PT ABC" are one alias. A name means one vendor (UNIQUE); a vendor may have many names, and the admin adds the
spellings the files use. Written by `vendor_matching.resolve_vendor` for every vendor it finds or makes by name.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [key](attributes/key.md) | Kunci nama unik hasil normalisasi `document_key` untuk menemukan kembali vendor dari variasi penulisan nama. |
| [vendor](attributes/vendor.md) | Relasi foreign key ke `Vendor` pemilik alias nama ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Menormalisasi `key` dengan `document_key` dan menolak nilai yang tidak memuat huruf maupun angka. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `VendorAlias` untuk plural nama admin dan constraint `key` tidak boleh kosong. |

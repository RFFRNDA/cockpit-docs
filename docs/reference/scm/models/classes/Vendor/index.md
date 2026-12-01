# Vendor

Supplier Registry managed by the Procurement Department.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class Vendor
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [certifications](attributes/certifications.md) | Relasi many-to-many ke `ClassSociety` melalui `VendorCertification`. |
| [code](attributes/code.md) | Kode unik internal vendor pada ERP atau registrasi pengadaan. |
| [contact_email](attributes/contact_email.md) | Alamat email kontak utama milik vendor. |
| [is_active](attributes/is_active.md) | Penanda apakah vendor berstatus aktif untuk transaksi pengadaan. |
| [name](attributes/name.md) | Nama perusahaan pemasok atau vendor. |
| [phone](attributes/phone.md) | Nomor telepon kontak vendor yang bersifat opsional. |

# Attributes (account_payable.services.vendor_matching)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [IN_CHUNK](IN_CHUNK.md) | - | Ukuran potongan maksimum (`5000`) untuk daftar parameter klausa `IN` pada pembacaan tabel vendor secara batch. |
| [logger](logger.md) | - | Instance logger modul `account_payable.services.vendor_matching` untuk mencatat penggabungan vendor dengan NPWP sama. |
| [WRITE_BATCH](WRITE_BATCH.md) | - | Ukuran batch (`1000`) untuk operasi `bulk_create` dan `bulk_update` saat `VendorBook` menyimpan data. |

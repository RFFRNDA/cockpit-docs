# Attributes (account_payable.services.instrument_import)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [DECIDED_FIELDS](DECIDED_FIELDS.md) | - | Set nama field (`'amount'`, `'currency'`) yang tidak boleh diubah apabila AP sudah masuk ke proposal yang diajukan atau final. |
| [OPTIONAL_HEADER](OPTIONAL_HEADER.md) | - | Tuple kolom opsional (`('Due Date',)`) yang boleh dihilangkan dari header file Excel impor instrumen. |
| [REQUIRED](REQUIRED.md) | - | Tuple kolom yang wajib diisi pada setiap baris file impor serta form tambah/ubah AP LC dan SKBDN. |
| [TEMPLATE_HEADER](TEMPLATE_HEADER.md) | - | Daftar delapan nama kolom standar pada template Excel impor AP LC dan SKBDN. |
| [TREASURY_HEADERS](TREASURY_HEADERS.md) | - | Pemetaan nama kolom alternatif dari sheet internal Treasury ke nama kolom `TEMPLATE_HEADER`. |

# Attributes (FacilityUsageDocument)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal dokumen dalam mata uang fasilitas milik daftar penggunaan terkait. |
| [expires_on](expires_on.md) | - | Tanggal jatuh tempo atau berakhirnya dokumen menurut rekap bank. |
| [instrument](instrument.md) | - | Relasi ke `PaymentInstrument` untuk jenis produk dokumen seperti SKBDN atau Bank Garansi. |
| [issued_on](issued_on.md) | - | Tanggal penerbitan dokumen menurut rekap bank. |
| [note](note.md) | - | Keterangan tambahan dokumen dari file rekap bank. |
| [number](number.md) | - | Nomor dokumen SKBDN atau garansi bank persis seperti tertulis di sheet rekap. |
| [project](project.md) | - | Relasi opsional ke `Project` yang disebut pada baris dokumen rekap bank. |
| [term_days](term_days.md) | - | Days from issue to expiry, or None while either is empty. Counted when asked, never stored. |
| [upas_status](upas_status.md) | - | Relasi opsional ke `InstrumentStatus` yang menyimpan Status UPAS dokumen di rekap bank. |
| [usage_list](usage_list.md) | - | Relasi foreign key ke `FacilityUsageList` yang memuat dokumen ini. |
| [vendor](vendor.md) | - | Relasi opsional ke `Vendor` penerima manfaat dokumen (kosong untuk garansi bank). |

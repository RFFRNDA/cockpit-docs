# Attributes (account_payable.services.facility_usage_import)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [COLUMNS](COLUMNS.md) | - | Daftar seluruh nama kolom yang dibaca dari sheet rekap fasilitas bank termasuk kolom hitungan `COUNTED`. |
| [COUNTED](COUNTED.md) | - | Tuple nama kolom hitungan tanggal bank (`Jangka Waktu SKBDN`, `Jumlah Hari UPAS`, `Day left`) yang tidak disimpan melainkan hanya dihitung sel terisinya. |
| [DOCUMENT_FIELDS](DOCUMENT_FIELDS.md) | - | Tuple nama field tingkat dokumen yang selnya di-merge di Excel dan disalin turun ke tiap baris tahapnya. |
| [EMPTY_COST](EMPTY_COST.md) | - | Frozenset penanda sel biaya kosong (`{'-'}`) sebagaimana tertulis pada sheet bank. |
| [FILL_DOWN](FILL_DOWN.md) | - | Daftar nama kolom header untuk `DOCUMENT_FIELDS` yang diisi turun saat membaca sel gabungan. |
| [GUARANTEES](GUARANTEES.md) | - | Frozenset nama produk kanonik garansi bank (`'BANK GARANSI'`, `'BG'`) yang tidak dibuatkan `Vendor` saat impor. |
| [HEADINGS](HEADINGS.md) | - | Pemetaan nama field internal ke tuple kemungkinan judul kolom di workbook rekap bank. |
| [LONGEST_NAME](LONGEST_NAME.md) | - | Panjang karakter maksimum nama penerima manfaat mengikuti field `Vendor.name`. |
| [LONGEST_NUMBER](LONGEST_NUMBER.md) | - | Panjang karakter maksimum nomor dokumen mengikuti field `FacilityUsageDocument.number`. |
| [LONGEST_PRODUCT](LONGEST_PRODUCT.md) | - | Panjang karakter maksimum nama produk mengikuti field `PaymentInstrument.name`. |
| [LONGEST_STATUS](LONGEST_STATUS.md) | - | Panjang karakter maksimum teks status mengikuti field `InstrumentStatus.name`. |
| [RUPIAH](RUPIAH.md) | - | Frozenset judul kolom nominal bertanda `(Rp)` untuk memvalidasi kesesuaian mata uang dengan fasilitas non-IDR. |
| [SHAPES](SHAPES.md) | - | Pemetaan jenis sheet (`outstanding`, `settled`) ke header kolom penentu struktur sheet outstanding atau pelunasan. |

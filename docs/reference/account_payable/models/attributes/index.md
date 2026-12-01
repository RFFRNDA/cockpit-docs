# Attributes (account_payable.models)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [AGE_SCORE_BOUNDS](AGE_SCORE_BOUNDS.md) | - | Batas hari umur AP `(30, 60, 90, 180)` untuk menentukan skor umur dari 1 sampai 5 pada perhitungan bobot prioritas `APEntry`. |
| [AGING_RULES_KEY](AGING_RULES_KEY.md) | - | Kunci cache bersama untuk menyimpan timeline aturan `AgingRule`. |
| [AGING_RULES_TTL](AGING_RULES_TTL.md) | - | Batas waktu simpan cache aturan `AgingRule` dalam satuan detik (`60`). |
| [AWAITING_MATCH](AWAITING_MATCH.md) | - | Ekspresi `Q` untuk `ErpPayment` yang belum tertaut ke `Installment` dan tidak dilepas manual sehingga siap dicocokkan otomatis. |
| [COVER_SEARCH](COVER_SEARCH.md) | - | Batas maksimum jumlah installment sisa (`12`) untuk pencarian subset optimal pada `_covering` sebelum memakai pencocokan berurutan. |
| [DEAD_STATES](DEAD_STATES.md) | - | Tuple status `ErpPayment` yang dianggap mati (dibatalkan, di-reverse, atau hilang dari ERP) dan tidak dihitung sebagai pembayaran aktif. |
| [DeadlineRule](DeadlineRule.md) | - | NamedTuple yang merepresentasikan satu baris aturan tenggat jawaban approval (`starts_on`, `days`, `cutoff`, `pk`) hasil pembacaan `AnswerDeadline.rules`. |
| [DISCARD_NOT_PERMITTED](DISCARD_NOT_PERMITTED.md) | - | Kode penolakan `DiscardRefusal` (`'treasury_only'`) saat pengguna tidak memiliki hak untuk membuang proposal pembayaran. |
| [DISTINCT_GONE](DISTINCT_GONE.md) | - | Pesan `ValidationError` saat salah satu vendor sudah terhapus ketika penandaan `VendorDistinct.mark` dijalankan. |
| [DISTINCT_NOT_PERMITTED](DISTINCT_NOT_PERMITTED.md) | - | Pesan `ValidationError` saat pengguna tidak memiliki izin untuk menyatakan dua vendor berbeda melalui `VendorDistinct.mark`. |
| [ERP_BILL_SOURCE](ERP_BILL_SOURCE.md) | - | Konstanta `source_table` (`'account_move'`) pada `APEntrySource` untuk klaim tagihan vendor ERP. |
| [ERP_PAYMENT_SOURCE](ERP_PAYMENT_SOURCE.md) | - | Konstanta `source_table` (`'account_payment'`) pada `InstallmentSource` untuk installment yang dibuat otomatis dari pembayaran ERP. |
| [GROUP_GONE](GROUP_GONE.md) | - | Pesan `ValidationError` saat salah satu vendor sudah tidak ditemukan ketika penggabungan via `Vendor.group` dijalankan. |
| [GROUP_KEYS](GROUP_KEYS.md) | - | Tuple nama anotasi pengelompokan daftar AP (`'project_group'`, `'kind_rank'`) yang dihasilkan `APEntryQuerySet.with_group_keys`. |
| [GROUP_NOT_PERMITTED](GROUP_NOT_PERMITTED.md) | - | Pesan `ValidationError` saat pengguna tidak memiliki izin untuk menggabungkan vendor via `Vendor.group`. |
| [IDR_SCORE_BOUNDS](IDR_SCORE_BOUNDS.md) | - | Batas nominal dalam IDR (100 juta hingga 50 miliar) untuk menentukan skor ukuran nilai dari 1 sampai 5 pada bobot prioritas `APEntry`. |
| [INSTALLMENTS_OVER_AMOUNT](INSTALLMENTS_OVER_AMOUNT.md) | - | Template pesan `ValidationError` ketika total nominal installment melebihi nominal `APEntry`. |
| [KIND_FILTER_LABELS](KIND_FILTER_LABELS.md) | - | Pemetaan kunci filter jenis AP (`goods`, `services`, `other`) ke label tampilannya masing-masing. |
| [KIND_FILTERS](KIND_FILTERS.md) | - | Pemetaan kunci filter jenis AP (`goods`, `services`, `other`) ke tuple nilai `payment_kind` yang dicakupnya. |
| [KIND_HEADING](KIND_HEADING.md) | - | Judul kolom atau grup jenis barang/jasa (`'Goods / services'`) pada tampilan daftar AP. |
| [KIND_LABELS](KIND_LABELS.md) | - | Pemetaan kode `payment_kind` (`'AD'`, `'AS'`, `'both'`, `''`) ke label tampilannya (`Goods`, `Services`, `Goods and services`, `Other`). |
| [KNOWN_STATES](KNOWN_STATES.md) | - | Tuple seluruh status `ErpPayment` yang sudah dikenali (draft, paid, dan `DEAD_STATES`). |
| [LEGACY_IMPORT_SOURCE](LEGACY_IMPORT_SOURCE.md) | - | Konstanta `source_table` lama (`'instrument_import'`) pada `APEntrySource` untuk menandai AP impor LC/SKBDN sebelum bermigrasi ke `ImportedDocument`. |
| [LINE_CANCELLED_REFUSAL](LINE_CANCELLED_REFUSAL.md) | - | Pesan penolakan persetujuan ketika pembayaran ERP untuk baris proposal sudah dibatalkan di ERP. |
| [LINE_PAID_REFUSAL](LINE_PAID_REFUSAL.md) | - | Pesan penolakan persetujuan ketika baris proposal sudah dibayar di ERP. |
| [MAX_INSTALLMENT_ROWS](MAX_INSTALLMENT_ROWS.md) | - | Batas maksimum jumlah baris installment (`2000`) dalam satu operasi `APEntry.set_installments`. |
| [NUMBERS_SEPARATOR](NUMBERS_SEPARATOR.md) | - | Karakter kontrol pemisah (ASCII 0x1F) yang dipakai untuk menggabungkan nomor pembayaran pada `APEntryQuerySet.with_payment_numbers`. |
| [PAID_BY_CASH](PAID_BY_CASH.md) | - | Konstanta nilai pilihan (`'cash'`) pada dialog penambahan proposal untuk menandai LC atau SKBDN dibayar dengan kas perusahaan. |
| [PAYMENT_KINDS](PAYMENT_KINDS.md) | - | Tuple terurut kode `payment_kind` (`'AD'`, `'AS'`, `'both'`, `''`) sesuai urutan tampilan grup pada daftar AP. |
| [PAYMENT_PREVIEW](PAYMENT_PREVIEW.md) | - | Jumlah maksimum nomor pembayaran ERP (`2`) yang ditampilkan per baris pada ringkasan `PaymentPreview`. |
| [UNTIED](UNTIED.md) | - | Ekspresi `Q` untuk memfilter `ErpPayment` yang belum tertaut ke `Installment` mana pun. |
| [VENDOR_PAIR_GONE](VENDOR_PAIR_GONE.md) | - | Kode `ValidationError` (`'gone'`) saat salah satu dari dua vendor sudah hilang sebelum aksi pengelompokan atau penandaan berbeda. |
| [VENDOR_PAIR_NOT_PERMITTED](VENDOR_PAIR_NOT_PERMITTED.md) | - | Kode `ValidationError` (`'treasury_only'`) saat pengguna tidak berwenang mengelola pasangan vendor. |
| [VENDOR_PAIR_SAME](VENDOR_PAIR_SAME.md) | - | Kode `ValidationError` (`'same_vendor'`) saat dua ID vendor yang dikirim untuk operasi pasangan ternyata merujuk vendor yang sama. |
| [VENDOR_PAIR_SAME_TEXT](VENDOR_PAIR_SAME_TEXT.md) | - | Pesan `ValidationError` ketika pengguna mencoba menggabungkan satu vendor dengan dirinya sendiri. |
| [WEIGHT_TIER_BOUNDS](WEIGHT_TIER_BOUNDS.md) | - | Batas ambang nilai bobot `(5, 12)` untuk mengelompokkan tingkat prioritas AP menjadi `low`, `medium`, atau `high` pada `weight_tier`. |

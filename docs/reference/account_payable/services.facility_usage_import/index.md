# account_payable.services.facility_usage_import

The recap of SKBDN and bank guarantees from the Biro Fasilitas Bank, read from a `.xlsx` and saved whole or not at all.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.facility_usage_import`

## Remarks

The file holds one or two sheets, told apart by their column headings and not by their names: the sheet with `Status UPAS`
lists the documents still outstanding, the sheet with `Tanggal Pelunasan` the stages already repaid. One document takes
several rows, one for each stage of its UPAS, and the cells that say what the document is are merged down its block, so
they read empty on the rows after the first (`ship_monitor.excel.read_shapes` fills them). A number that is on both sheets
is one document, with the stages of both.

The newest list of a facility stands (`FacilityUsageList.standing_on`), so a list saved without the rows that could not be
read would hide them from whoever reads the facility: one unreadable row saves nothing, and the errors name the sheet and
the row of the file. What the bank's own file counts from the dates (`Jumlah Hari UPAS`, `Day left`, `Jangka Waktu SKBDN`)
is not read, and the result says how many cells of it were filled. A row is written one by one, so the audit log holds the
list and each document. Nothing here matches a document to an AP: that is read when the page is drawn.

## Classes

| Class | Description |
| :--- | :--- |
| [DocumentRead](classes/DocumentRead/index.md) | A document as its rows say it: the cells of its block, the stages of every row of it, and where it first stands. |
| [RecapResult](classes/RecapResult/index.md) | What `import_recap` did: the list it wrote (None when it wrote nothing), the counts, and what it did not read. |
| [StageRead](classes/StageRead/index.md) | Dataclass yang menampung data satu baris tahap UPAS hasil pembacaan sheet rekap bank sebelum disimpan. |

## Functions

| Function | Description |
| :--- | :--- |
| [import_recap](functions/import_recap.md) | Read the `.xlsx` `source` and save it as the recap of `facility` as of `as_of` (a day that is not after today); returns what happened, `result.errors` holding `(Excel row or None, why)` for each problem, and nothing is saved then. |
| [save](functions/save.md) | The list of `facility` as of `as_of` with `documents` (`DocumentRead`s), or nothing: a document whose project is not known, or whose beneficiary no vendor can be made of, goes into `result.errors` and rolls the whole list back, the vendors made for the documents before it included. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [COLUMNS](attributes/COLUMNS.md) | Daftar seluruh nama kolom yang dibaca dari sheet rekap fasilitas bank termasuk kolom hitungan `COUNTED`. |
| [COUNTED](attributes/COUNTED.md) | Tuple nama kolom hitungan tanggal bank (`Jangka Waktu SKBDN`, `Jumlah Hari UPAS`, `Day left`) yang tidak disimpan melainkan hanya dihitung sel terisinya. |
| [DOCUMENT_FIELDS](attributes/DOCUMENT_FIELDS.md) | Tuple nama field tingkat dokumen yang selnya di-merge di Excel dan disalin turun ke tiap baris tahapnya. |
| [EMPTY_COST](attributes/EMPTY_COST.md) | Frozenset penanda sel biaya kosong (`{'-'}`) sebagaimana tertulis pada sheet bank. |
| [FILL_DOWN](attributes/FILL_DOWN.md) | Daftar nama kolom header untuk `DOCUMENT_FIELDS` yang diisi turun saat membaca sel gabungan. |
| [GUARANTEES](attributes/GUARANTEES.md) | Frozenset nama produk kanonik garansi bank (`'BANK GARANSI'`, `'BG'`) yang tidak dibuatkan `Vendor` saat impor. |
| [HEADINGS](attributes/HEADINGS.md) | Pemetaan nama field internal ke tuple kemungkinan judul kolom di workbook rekap bank. |
| [LONGEST_NAME](attributes/LONGEST_NAME.md) | Panjang karakter maksimum nama penerima manfaat mengikuti field `Vendor.name`. |
| [LONGEST_NUMBER](attributes/LONGEST_NUMBER.md) | Panjang karakter maksimum nomor dokumen mengikuti field `FacilityUsageDocument.number`. |
| [LONGEST_PRODUCT](attributes/LONGEST_PRODUCT.md) | Panjang karakter maksimum nama produk mengikuti field `PaymentInstrument.name`. |
| [LONGEST_STATUS](attributes/LONGEST_STATUS.md) | Panjang karakter maksimum teks status mengikuti field `InstrumentStatus.name`. |
| [RUPIAH](attributes/RUPIAH.md) | Frozenset judul kolom nominal bertanda `(Rp)` untuk memvalidasi kesesuaian mata uang dengan fasilitas non-IDR. |
| [SHAPES](attributes/SHAPES.md) | Pemetaan jenis sheet (`outstanding`, `settled`) ke header kolom penentu struktur sheet outstanding atau pelunasan. |

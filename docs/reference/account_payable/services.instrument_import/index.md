# account_payable.services.instrument_import

LC and SKBDN payables from treasury's Excel file.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.instrument_import`

## Remarks

ERP has no register of these documents, only the payment that debits one when
its bill falls due, so the ETL cannot bring the document itself. Each row
becomes one `APEntry` plus one full `Installment`, due on the row's Due Date
when the row has one. Document Number is the number as it reads on
the document: ERP's debits are matched to it ignoring case and punctuation
(`document_key`), and an AP the sync already made for the same document is
adopted rather than duplicated. Received Date, the day the document reached treasury,
fills `APEntry.treasury_received_date`, the day the AP is priced at. An imported AP has no voucher date,
so aging runs from it too (`APEntry.aging_start`).

Uploading a document again updates it, the way `etl.ap_entry_load` reruns:
only APs carrying an `ImportedDocument` of this import are looked up, by
instrument and `document_key`, so an AP typed by hand with the same number is
never touched, and an unchanged row is not written. That key is unique in the
database, so two uploads at once cannot make two APs of one document. The file is all-or-nothing: one bad row imports nothing, so
treasury fixes the file and uploads it again instead of working out which
rows already went in.

## Classes

| Class | Description |
| :--- | :--- |
| [ImportResult](classes/ImportResult/index.md) | Dataclass turunan `TableResult` yang mencatat jumlah AP baru, diperbarui, dan tidak berubah dari impor LC/SKBDN. |

## Functions

| Function | Description |
| :--- | :--- |
| [add_payable](functions/add_payable.md) | Create one payable from the Add AP form; returns `(column, message)` errors (empty when created). |
| [edit_payable](functions/edit_payable.md) | `by` changes AP `pk` from the Edit AP form; returns `(column, message)` errors (empty when saved). |
| [free_installment](functions/free_installment.md) | What `_free_installment` finds for `entry`: the installment its due date field moves, if any. |
| [import_instruments](functions/import_instruments.md) | Import every row of `fileobj` (.xlsx, `TEMPLATE_HEADER` columns), or none. |
| [mark_opened](functions/mark_opened.md) | `by` records that the bank opened LC or SKBDN `pk`, with the terms it holds; returns `(column, message)` errors. |
| [unmark_opened](functions/unmark_opened.md) | `by` takes back that the bank opened `pk`: the terms go and the document is outstanding again. |
| [write_template](functions/write_template.md) | An empty import file: the header row only. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DECIDED_FIELDS](attributes/DECIDED_FIELDS.md) | Set nama field (`'amount'`, `'currency'`) yang tidak boleh diubah apabila AP sudah masuk ke proposal yang diajukan atau final. |
| [OPTIONAL_HEADER](attributes/OPTIONAL_HEADER.md) | Tuple kolom opsional (`('Due Date',)`) yang boleh dihilangkan dari header file Excel impor instrumen. |
| [REQUIRED](attributes/REQUIRED.md) | Tuple kolom yang wajib diisi pada setiap baris file impor serta form tambah/ubah AP LC dan SKBDN. |
| [TEMPLATE_HEADER](attributes/TEMPLATE_HEADER.md) | Daftar delapan nama kolom standar pada template Excel impor AP LC dan SKBDN. |
| [TREASURY_HEADERS](attributes/TREASURY_HEADERS.md) | Pemetaan nama kolom alternatif dari sheet internal Treasury ke nama kolom `TEMPLATE_HEADER`. |

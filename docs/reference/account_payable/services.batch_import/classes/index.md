# Classes (account_payable.services.batch_import)

| Class | Description |
| :--- | :--- |
| [BatchImportResult](BatchImportResult/index.md) | Dataclass turunan `TableResult` yang menampung hasil pemrosesan daftar nomor pembayaran beserta batch tujuan, hitungan penautan, dan log impor. |
| [Outcome](Outcome/index.md) | What one number of the list became: `kind` is an outcome code, `batch` the proposal when it went into one. |
| [Problem](Problem/index.md) | One reason a number was not added (a race for an installment, or a list that is empty or too long, has no row). |
| [UploadedNumbers](UploadedNumbers/index.md) | What an upload lists, read and not imported: `numbers` is `[(row, number)]`, empty when `errors` say why not. |

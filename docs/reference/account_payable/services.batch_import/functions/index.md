# Functions (account_payable.services.batch_import)

| Function | Description |
| :--- | :--- |
| [import_batch](import_batch.md) | Import every payment number of `fileobj` (.xlsx, `TEMPLATE_HEADER` column) as `by`'s batch, or none. |
| [import_pasted](import_pasted.md) | Import every payment number of `pasted` (see `_tokens`) as `by`'s batch, or none; a row is a line of it. |
| [outcome_text](outcome_text.md) | The words for an outcome code of `PaymentNumberImportRow`: a placement's, else the problem's message. |
| [read_upload](read_upload.md) | The `(row, number)` pairs of `fileobj` (.xlsx, `TEMPLATE_HEADER` column), without importing any. |
| [write_template](write_template.md) | An empty import file: the header row only. |

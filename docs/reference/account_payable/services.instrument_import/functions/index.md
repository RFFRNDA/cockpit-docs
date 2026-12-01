# Functions (account_payable.services.instrument_import)

| Function | Description |
| :--- | :--- |
| [add_payable](add_payable.md) | Create one payable from the Add AP form; returns `(column, message)` errors (empty when created). |
| [edit_payable](edit_payable.md) | `by` changes AP `pk` from the Edit AP form; returns `(column, message)` errors (empty when saved). |
| [free_installment](free_installment.md) | What `_free_installment` finds for `entry`: the installment its due date field moves, if any. |
| [import_instruments](import_instruments.md) | Import every row of `fileobj` (.xlsx, `TEMPLATE_HEADER` columns), or none. |
| [mark_opened](mark_opened.md) | `by` records that the bank opened LC or SKBDN `pk`, with the terms it holds; returns `(column, message)` errors. |
| [unmark_opened](unmark_opened.md) | `by` takes back that the bank opened `pk`: the terms go and the document is outstanding again. |
| [write_template](write_template.md) | An empty import file: the header row only. |

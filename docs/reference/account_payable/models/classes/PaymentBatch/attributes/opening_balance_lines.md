# opening_balance_lines

`[(finance.OpeningBalance row, its IDR)]`, IDR first; empty when none was chosen or taken.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

The rows pinned by a choice or at submit, each with the IDR it was priced at then. A draft with none pinned
reads what it takes for today without being told (`_auto_rows`). An IDR figure is None when its currency had
no rate.

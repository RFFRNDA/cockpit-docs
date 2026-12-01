# Methods (APEntryQuerySet)

| Method | Description |
| :--- | :--- |
| [addable](addable.md) | The open APs that can still go into a batch: part of `amount` not split into installments, or a free installment. |
| [cancelled](cancelled.md) | Every ERP payment dead. Not an imported document: it stays owed when a payment of it dies. |
| [imported](imported.md) | APs the LC/SKBDN import made: the document, not ERP, decides their amount and vendor. |
| [open](open.md) | Memfilter `APEntry` yang berstatus `'open'` melalui alias `_status_case`. |
| [opened](opened.md) | LC and SKBDN the bank has opened: the ones with a row of `InstrumentTerms`. |
| [paid](paid.md) | Memfilter `APEntry` yang seluruh pembayarannya sudah posted atau seluruh terminnya dicatat lunas secara manual. |
| [paid_since](paid_since.md) | Paid APs whose money moved at or after the moment `since`. |
| [ranked](ranked.md) | Highest `APEntry.priority` first, ties to the newest `pk`: the order of the AP list, worked out in the database. |
| [standing_by_vendor](standing_by_vendor.md) | `{vendor id: VendorStanding}` of the open and paid APs this queryset keeps that have a vendor. |
| [sum_by_day](sum_by_day.md) | `unpaid_plan` summed per day, as `unpaid_by_day` returns it. |
| [unopened](unopened.md) | LC and SKBDN still outstanding: no row of `InstrumentTerms` yet. |
| [unpaid_by_day](unpaid_by_day.md) | `({day: IDR}, skipped)`: what the open APs here still owe, on the day it is planned. |
| [unpaid_plan](unpaid_plan.md) | `(now, planned, skipped)`: `unpaid_by_day` row by row, before it is summed per day. |
| [unrecognised](unrecognised.md) | Memfilter `APEntry` yang memiliki `ErpPayment` berstatus di luar `KNOWN_STATES`. |
| [with_approved_amount](with_approved_amount.md) | Annotate `approved_amount`: the part of `amount` approved for payment. |
| [with_first_batched_at](with_first_batched_at.md) | Annotate `first_batched_at`: when an installment of the AP was first submitted in a batch, or None. |
| [with_group_keys](with_group_keys.md) | Annotate what the AP list groups by: `payment_kind` (`with_payment_kind`), `kind_rank` (its place in`PAYMENT_KINDS`, so the groups come as a list names them) and `project_group` (the codes of the AP's projects, joined in the order the database gives them, NULL for an AP without one so that it comes last). |
| [with_idr](with_idr.md) | Alias `idr_figure`, the amount in IDR at the rate of the day treasury received it (else `today`), and `idr_missing`, 1 for an AP whose currency has no rate. |
| [with_idr_progress](with_idr_progress.md) | Alias `idr_paid` and `idr_remaining`, what `with_payment_progress` calls `paid_amount` and `remaining_amount` in IDR, and `idr_paid_missing` and `idr_remaining_missing`, 1 for an AP with such an amount that has no rate. |
| [with_idr_standing](with_idr_standing.md) | Each AP with its three rupiah figures as plain values: `figure` (billed), `paid_figure` and `left_figure`, and `lacking`, 1 when the AP has no rate for any of them. |
| [with_imported](with_imported.md) | Annotate `imported_flag` with the rule of `imported`; `APEntry.is_imported` answers from it when it is there. |
| [with_number_text](with_number_text.md) | Alias `number_text`: what `APEntry.number` joins (the numbers of its ERP payments, else its document number), so a list can be put in order by the number it prints. A subquery over the payments of each AP, worked out only by a query that orders by it. |
| [with_payment_kind](with_payment_kind.md) | Annotate `payment_kind`: the ending of vendor code its ERP payments carry, one of `PAYMENT_KINDS`. |
| [with_payment_numbers](with_payment_numbers.md) | Annotate `payment_numbers`: what `APEntry.numbers` lists of the payments, joined by `NUMBERS_SEPARATOR`. |
| [with_payment_preview](with_payment_preview.md) | Annotate `erp_payment_count` and `first_payment_number`, and load the first `PAYMENT_PREVIEW` payments into `first_payments`. |
| [with_payment_progress](with_payment_progress.md) | Annotate `paid_amount` and `batched_amount`, in the AP's currency, for `APEntry.payment_progress`. |
| [with_payment_status](with_payment_status.md) | Annotate `payment_status`: 'open', 'paid', 'cancelled' or 'unrecognised', for every row in one query. |

# APEntryQuerySet

Paid, cancelled, unrecognised and open follow how the AP's money went out.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `GuardedQuerySet`

```python
class APEntryQuerySet
```

## Remarks

Treasury's rule: draft is not yet paid, posted is paid. An AP with ERP
payments is cancelled when none is live (`DEAD_STATES`), unrecognised
when a live one is in a state treasury has not classified (`confirm`,
...), and paid when every live one is posted and they cover `amount`.
An AP without them (an LC/SKBDN not yet debited in ERP, CSV) is paid when
its installments cover `amount` and treasury recorded each as paid
(`ManualPayment`); it is never cancelled nor unrecognised. An imported
LC/SKBDN whose ERP debits arrived follows them like any AP, except that
it is never cancelled. Open is the rest.

Approval is a separate question: `with_approved_amount` sums what the CEO
approved in finalized batches, which is not yet money out of the bank.

## Methods

| Method | Description |
| :--- | :--- |
| [addable](methods/addable.md) | The open APs that can still go into a batch: part of `amount` not split into installments, or a free installment. |
| [cancelled](methods/cancelled.md) | Every ERP payment dead. Not an imported document: it stays owed when a payment of it dies. |
| [imported](methods/imported.md) | APs the LC/SKBDN import made: the document, not ERP, decides their amount and vendor. |
| [open](methods/open.md) | Memfilter `APEntry` yang berstatus `'open'` melalui alias `_status_case`. |
| [opened](methods/opened.md) | LC and SKBDN the bank has opened: the ones with a row of `InstrumentTerms`. |
| [paid](methods/paid.md) | Memfilter `APEntry` yang seluruh pembayarannya sudah posted atau seluruh terminnya dicatat lunas secara manual. |
| [paid_since](methods/paid_since.md) | Paid APs whose money moved at or after the moment `since`. |
| [ranked](methods/ranked.md) | Highest `APEntry.priority` first, ties to the newest `pk`: the order of the AP list, worked out in the database. |
| [standing_by_vendor](methods/standing_by_vendor.md) | `{vendor id: VendorStanding}` of the open and paid APs this queryset keeps that have a vendor. |
| [sum_by_day](methods/sum_by_day.md) | `unpaid_plan` summed per day, as `unpaid_by_day` returns it. |
| [unopened](methods/unopened.md) | LC and SKBDN still outstanding: no row of `InstrumentTerms` yet. |
| [unpaid_by_day](methods/unpaid_by_day.md) | `({day: IDR}, skipped)`: what the open APs here still owe, on the day it is planned. |
| [unpaid_plan](methods/unpaid_plan.md) | `(now, planned, skipped)`: `unpaid_by_day` row by row, before it is summed per day. |
| [unrecognised](methods/unrecognised.md) | Memfilter `APEntry` yang memiliki `ErpPayment` berstatus di luar `KNOWN_STATES`. |
| [with_approved_amount](methods/with_approved_amount.md) | Annotate `approved_amount`: the part of `amount` approved for payment. |
| [with_first_batched_at](methods/with_first_batched_at.md) | Annotate `first_batched_at`: when an installment of the AP was first submitted in a batch, or None. |
| [with_group_keys](methods/with_group_keys.md) | Annotate what the AP list groups by: `payment_kind` (`with_payment_kind`), `kind_rank` (its place in`PAYMENT_KINDS`, so the groups come as a list names them) and `project_group` (the codes of the AP's projects, joined in the order the database gives them, NULL for an AP without one so that it comes last). |
| [with_idr](methods/with_idr.md) | Alias `idr_figure`, the amount in IDR at the rate of the day treasury received it (else `today`), and `idr_missing`, 1 for an AP whose currency has no rate. |
| [with_idr_progress](methods/with_idr_progress.md) | Alias `idr_paid` and `idr_remaining`, what `with_payment_progress` calls `paid_amount` and `remaining_amount` in IDR, and `idr_paid_missing` and `idr_remaining_missing`, 1 for an AP with such an amount that has no rate. |
| [with_idr_standing](methods/with_idr_standing.md) | Each AP with its three rupiah figures as plain values: `figure` (billed), `paid_figure` and `left_figure`, and `lacking`, 1 when the AP has no rate for any of them. |
| [with_imported](methods/with_imported.md) | Annotate `imported_flag` with the rule of `imported`; `APEntry.is_imported` answers from it when it is there. |
| [with_number_text](methods/with_number_text.md) | Alias `number_text`: what `APEntry.number` joins (the numbers of its ERP payments, else its document number), so a list can be put in order by the number it prints. A subquery over the payments of each AP, worked out only by a query that orders by it. |
| [with_payment_kind](methods/with_payment_kind.md) | Annotate `payment_kind`: the ending of vendor code its ERP payments carry, one of `PAYMENT_KINDS`. |
| [with_payment_numbers](methods/with_payment_numbers.md) | Annotate `payment_numbers`: what `APEntry.numbers` lists of the payments, joined by `NUMBERS_SEPARATOR`. |
| [with_payment_preview](methods/with_payment_preview.md) | Annotate `erp_payment_count` and `first_payment_number`, and load the first `PAYMENT_PREVIEW` payments into `first_payments`. |
| [with_payment_progress](methods/with_payment_progress.md) | Annotate `paid_amount` and `batched_amount`, in the AP's currency, for `APEntry.payment_progress`. |
| [with_payment_status](methods/with_payment_status.md) | Annotate `payment_status`: 'open', 'paid', 'cancelled' or 'unrecognised', for every row in one query. |

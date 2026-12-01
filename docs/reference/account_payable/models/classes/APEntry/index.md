# APEntry

One payable: who is paid, how much, and the document it rests on.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class APEntry
```

## Remarks

An AP synced from ERP rests on one or more ERP payments (`erp_payments`):
treasury splits a partial payment in two there. Their state says paid or
cancelled (`is_paid`, `APEntryQuerySet`); aging runs from `aging_start`
(`treasury_received_date` or `voucher_date`, by `AgingRule`), and the IDR figure is
converted on read (`amount_idr`) at the rate of `treasury_received_date`,
never stored.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [aging_start](attributes/aging_start.md) | The day this AP's age counts from, or None: by the `AgingRule` of the day it was received. |
| [amount](attributes/amount.md) | Nominal total tagihan AP dalam satuan `currency` yang disinkronkan dari jumlah pembayaran ERP aktif untuk AP asal ERP. |
| [amount_idr](attributes/amount_idr.md) | Properti yang mengonversi `amount` ke IDR menggunakan kurs pada `treasury_received_date` atau hari ini. |
| [audit_prefetch](attributes/audit_prefetch.md) | Tuple relasi (`vendor`, `erp_payments`) yang di-prefetch oleh `audit.batch` sebelum penghapusan AP agar log audit tidak memicu query tambahan. |
| [bill_remaining](attributes/bill_remaining.md) | What ERP says is left to pay on the vendor bills this AP claims, or None. |
| [btd_vers](attributes/btd_vers.md) | The BTD/VER numbers in the Check No of this AP's payments, each once, sorted: what vendors quote about it. |
| [currency](attributes/currency.md) | Relasi opsional ke `Currency` mata uang tagihan AP, atau null jika bermata uang IDR. |
| [description](attributes/description.md) | `label` with vendor and amount, to tell one AP from another. |
| [document_number](attributes/document_number.md) | Nomor dokumen AP untuk baris impor LC/SKBDN atau CSV yang juga dipakai mencocokkan debit di ERP. |
| [draws_on_facility](attributes/draws_on_facility.md) | Paid by drawing on a facility, so not out of the cash a proposal counts (`PaymentBatch._cash_ids`). |
| [from_erp](attributes/from_erp.md) | Whether any ERP payment stands behind this AP: the count of `with_payment_preview` when the row has it, else a cheap exists query. |
| [instrument](attributes/instrument.md) | Relasi opsional ke `PaymentInstrument` untuk jenis instrumen penyelesaian pembayaran seperti TT, LC, atau SKBDN. |
| [is_cancelled](attributes/is_cancelled.md) | Properti boolean yang bernilai benar ketika status AP ini adalah `'cancelled'`. |
| [is_imported](attributes/is_imported.md) | Made by the LC/SKBDN import: the document, not ERP, decides its amount and vendor. |
| [is_open](attributes/is_open.md) | Properti boolean yang bernilai benar ketika status AP ini adalah `'open'`. |
| [is_paid](attributes/is_paid.md) | Properti boolean yang bernilai benar ketika status AP ini adalah `'paid'`. |
| [is_termin](attributes/is_termin.md) | Whether this AP is paid in pieces: more than one live ERP payment, or more than one installment. |
| [is_unrecognised](attributes/is_unrecognised.md) | Properti boolean yang bernilai benar ketika status AP ini adalah `'unrecognised'`. |
| [label](attributes/label.md) | How treasury names this AP on screen: its numbers, else vendor and amount. |
| [number](attributes/number.md) | The one number to label this AP with, '' without any. |
| [numbers](attributes/numbers.md) | ERP payment numbers, the original first; else the document number. |
| [objects](attributes/objects.md) | Manager bawaan `APEntry` yang menggunakan `APEntryQuerySet`. |
| [payee_name](attributes/payee_name.md) | Who ERP paid: the vendor's name, else the name of the partner of the first payment that has one, else ''. |
| [payment_preview](attributes/payment_preview.md) | `PaymentPreview`: the first `PAYMENT_PREVIEW` ERP payments of this AP and how many it has. |
| [payment_progress](attributes/payment_progress.md) | `PaymentProgress` of this AP, or None while it has no amount. Needs `with_payment_progress`. |
| [payment_text](attributes/payment_text.md) | How this LC or SKBDN is paid as a line of a proposal says it (`PaymentMethod.describe`); empty for any other payable. |
| [project_codes](attributes/project_codes.md) | The codes of `projects`, comma-joined; '' without any. Reads through `.all()` for a prefetch. |
| [project_labels](attributes/project_labels.md) | Each of `projects` as the project writes itself, ordered by code; empty without any. Reads through `.all()` for a prefetch. |
| [projects](attributes/projects.md) | Relasi many-to-many ke `Project` melalui model perantara `APEntryProject`. |
| [short_label](attributes/short_label.md) | `label` for a control that names its row: the first number and how many payments follow it, never all of them. |
| [treasury_received_date](attributes/treasury_received_date.md) | Tanggal dokumen diterima operasional treasury yang menjadi tanggal acuan konversi kurs IDR. |
| [unpaid_amount](attributes/unpaid_amount.md) | What of `amount` is not paid yet, in the AP's currency, or None while it has no amount. |
| [vendor](attributes/vendor.md) | Relasi opsional ke `Vendor` pihak ketiga penerima pembayaran, atau null untuk pembayaran internal. |
| [voucher_date](attributes/voucher_date.md) | Tanggal pembuatan voucher di ERP (`transfer_date`) yang dipakai untuk menghitung umur AP saat `AgingRule` memilih `voucher`. |

## Methods

| Method | Description |
| :--- | :--- |
| [absorb](methods/absorb.md) | Take everything of `other`, a second AP of this AP's LC/SKBDN document and vendor, into this AP and delete it. |
| [absorb_refusal](methods/absorb_refusal.md) | Why `other`, a second AP of this AP's LC/SKBDN document and vendor, cannot be taken into this one; None when it can. |
| [age_days](methods/age_days.md) | Whole days since `aging_start`; 0 without it. |
| [amount_idr_from](methods/amount_idr_from.md) | `amount` in IDR at the rate of the day treasury received it, else today. |
| [apply_ties](methods/apply_ties.md) | `by`, who proposes payments (Treasury), ties each of `pairs` (`suggest_ties`), then sizes the installment left to pay. |
| [audit_facts](methods/audit_facts.md) | What the log keeps of this AP when someone changes or deletes it, as `{field: text}`. |
| [cover_surplus](methods/cover_surplus.md) | Make each posted payment of this AP pay the free installments its surplus covers; returns how many it took. |
| [delete_imported](methods/delete_imported.md) | `by`, who holds the Delete level of `rbac.LC`, deletes this AP and its installments; returns how many installments went. |
| [deletion_plan](methods/deletion_plan.md) | What deleting this AP takes with it, read once as a `DeletionPlan` for the dialog, the delete and the log row. |
| [deletion_refusal](methods/deletion_refusal.md) | `(code, message)` saying why this AP cannot be deleted by hand, or None when it can. Reads, takes no lock. |
| [derive_installments](methods/derive_installments.md) | Give every live ERP payment without an installment one, within what is still unscheduled. |
| [derive_installments_of_paid](methods/derive_installments_of_paid.md) | `derive_installments` for an AP that is paid, which that one refuses. |
| [derive_locked](methods/derive_locked.md) | `{pk: DerivedInstallments}` of `derive_installments` for each of the payables `ids`, held locked and open. |
| [erp_payment_summary](methods/erp_payment_summary.md) | What the ERP payments add up to per state, as `ErpStateTotal`s: known states first, then the rest. |
| [keeper_of](methods/keeper_of.md) | The AP that keeps an LC/SKBDN document which `entries`, APs of one vendor, hold twice; None when a person chooses. |
| [link_payments](methods/link_payments.md) | Point each live ERP payment without an installment at a matching one, except those treasury let go of. |
| [link_payments_of](methods/link_payments_of.md) | `link_payments` for each of the payables `ids`: the payments, then the free installments, read once for all of them. |
| [manual_payments](methods/manual_payments.md) | The payments Treasury recorded outside ERP on this AP's installments (`ManualPayment`). |
| [priority](methods/priority.md) | Sort key, highest first: `weight`, then IDR amount, then age. No rate sorts last. |
| [proposal_answers](methods/proposal_answers.md) | The reviewers' answers (`LineDecision`) on `proposal_lines`: what leaves a proposal with this AP. |
| [proposal_lines](methods/proposal_lines.md) | This AP's lines in the payment proposals of any stage (`PaymentBatchLine`), by proposal. |
| [purge_unpayable](methods/purge_unpayable.md) | Take out of this AP the payments whose stored kind is one of `kinds` (no payable), and the ERP ids in `also` (payments the sync files again on their own, `notice` telling the reviewers who lose an answer why), and the AP when nothing else is on it; `Purged` says what went. |
| [refresh_amount](methods/refresh_amount.md) | Set `amount` to the sum of the live ERP payments. |
| [schedule_installments](methods/schedule_installments.md) | Create one `Installment` per `(amount, due_date)` in `schedule`; due_date may be None. |
| [schedule_remainders](methods/schedule_remainders.md) | `schedule_installments([(amount, None)])` for each AP of `splits`, `{pk: amount}`; returns the installments made, in key order. |
| [scheduled_amount](methods/scheduled_amount.md) | What the installments of this AP add up to, each at `settled_amounts`. |
| [set_installments](methods/set_installments.md) | Bring this AP's editable installments to `rows`, a list of `(id or None, amount, due_date)`. |
| [settle_posted_payments](methods/settle_posted_payments.md) | `apply_ties` for the posted payments of this AP that pay nothing: ERP paid them, so they need no confirming. |
| [settled_amounts](methods/settled_amounts.md) | `{installment pk: amount}` of this AP, an installment ERP paid for less than its amount at what was paid. |
| [suggest_ties](methods/suggest_ties.md) | `TiePair`s of live ERP payments that pay nothing and free installments, for treasury to confirm; writes nothing. |
| [to_idr](methods/to_idr.md) | `amount` of this AP's currency in IDR at the rate in force on `day`. |
| [unscheduled_amount](methods/unscheduled_amount.md) | `amount` not yet split into installments, in the AP's own currency. |
| [weight](methods/weight.md) | Payment priority from 1 to 25: age score times IDR size score, each 1 to 5. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `APEntry` yang mendefinisikan nama verbose dan indeks pada kolom `document_number`. |

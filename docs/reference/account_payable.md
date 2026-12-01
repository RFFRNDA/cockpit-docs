# account_payable

## `account_payable.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `APEntry` | One payable: who is paid, how much, and the document it rests on. |
| `APEntryProject` | One project an AP is charged to. |
| `APEntryQuerySet` | Paid, cancelled, unrecognised and open follow how the AP's money went out. |
| `APEntrySource` | A vendor bill an `APEntry` from ERP pays, other than the ERP payments that made it. |
| `AgingRule` | From `starts_on` until the next row starts, an AP received in that stretch ages from `column`. |
| `AnswerDeadline` | When the column of a role in the approval matrix must have answered: `days` whole days after the day the proposal was submitted, at `cutoff`. |
| `AnswerPlan` | What answering a set of lines one way does to one person's column (`PaymentBatch.answer_plan`). |
| `AppliedTies` | What `APEntry.apply_ties` did: payments tied, what became of the resize (`RESIZE*`), and the new amount when `RESIZED` or `REMAINDER`. |
| `ApprovalSeat` | Where the people who hold `role` stand among the columns of the payment approval matrix, from the left. |
| `AskedPaymentNumber` | A payment number a sync run for numbers read from ERP and loaded, remembered for `WINDOW`. |
| `BankSnapshot` | A snapshot of what a bank says as of a day, written by a person from the list Treasury received from it (an upload |
| `BillRemaining` | What ERP says is left to pay on one vendor bill an AP claims (`account_move.amount_residual`, "Amount Due"). |
| `Btd` | A BTD number as the bank's Obligo list quotes it, kept once however it is spelled. |
| `CurrencyPosition` | One currency of a proposal column: what it approves in that currency and what is left of that currency's cash. |
| `DecidersProgress` | How far the columns that decide before the final one are (`PaymentBatch.deciders_progress`). |
| `DeletionPlan` | What deleting an AP takes with it (`APEntry.deletion_plan`), read once for the dialog, the delete and the log row. |
| `DerivedInstallments` | What `APEntry.derive_installments` did: installments made, payments tied to one that already existed, payments left without, installments that took their payment's new amount. |
| `DiscardRefusal` | Why a person may not discard a proposal (`PaymentBatch.discard_refusal_for`): the `code` of the refusal and its sentence. |
| `ErpChangesApplied` | What `PaymentBatch.apply_erp_changes` did: the batch it recorded (None when no line was paid) and the line counts. |
| `ErpPartner` | An ERP `res_partner` that received a payment, with the name and tax number ERP gives it. |
| `ErpPartnerPaid` | What ERP shows as paid to one partner in one currency on one day: the sum, and how many payments make it. |
| `ErpPayment` | One ERP payment document (`account_payment`, treasury's O15) behind an AP. |
| `ErpStateTotal` | The ERP payments of an AP in one `state`: how many and how much. `badge` is the `(label, tone)` of `ErpPayment.badge`, so the badge partial draws a total as it draws a payment. |
| `FacilityPayment` | The facility an LC or SKBDN is paid by drawing on: its `PaymentMethod` draws on a facility exactly when it has this. |
| `FacilityUsageDocument` | One SKBDN or bank guarantee of a `FacilityUsageList`, as the bank's recap writes it. |
| `FacilityUsageList` | What the bank says its documents (SKBDN, bank guarantees) draw on a facility, as of a day: the recap Treasury |
| `Grouped` | What `Vendor.group` did: the name of the vendor that stays, the name of the one that went, and how many APs moved. |
| `HeldErpPayment` | An ERP payment the sync keeps out of the ledger until ERP or Treasury settles why; the attention page lists it. |
| `HistoryStep` | One line of a proposal's history (`PaymentBatch.approval_history`): who did something, when, and what. |
| `ImportedDocument` | The file row an AP was imported from, by the key a re-upload finds it with. |
| `Installment` | One termin of an `APEntry`: part of its amount, due on a date when it has one. |
| `InstallmentPool` | What `ErpPayment.link_installment` chooses among, read once for some APs and kept in step with the matches made. |
| `InstallmentQuerySet` | - |
| `InstallmentSource` | The ERP payment (`account_payment`) an `Installment` was made from by `APEntry.derive_installments`. |
| `InstrumentStatus` | The status Treasury gives an LC or SKBDN, as it writes it (`C`, `E`, ...), and the Status UPAS and Status Dokumen |
| `InstrumentTerms` | What the bank holds against an LC or SKBDN it has opened: the cash blocked as collateral, the day it expires and |
| `LineDecision` | One person's approve/reject on one batch line in one stage: a cell of the matrix. |
| `LineDecisionQuerySet` | - |
| `ManualPayment` | One installment paid outside ERP, as treasury recorded it. |
| `ObligoLine` | One row of an Obligo list: the BTD, and the vendor and the day it falls due when whoever pasted it knows them. |
| `ObligoList` | What the bank says the company owes it under one facility, as of a day: the list Treasury pastes from the bank. |
| `PaymentBatch` | Installments treasury proposes together, decided per line in a matrix; or recorded once they were paid. |
| `PaymentBatchBalance` | One balance a payment proposal rests on: a `finance.OpeningBalance` row (one source in one currency) and the rate |
| `PaymentBatchBalanceManager` | - |
| `PaymentBatchEvent` | One thing that happened to a proposal, who did it and when. Never edited or deleted. |
| `PaymentBatchLine` | One installment proposed in one batch. The AP is `installment.ap_entry`. |
| `PaymentBatchLineQuerySet` | - |
| `PaymentBatchQuerySet` | - |
| `PaymentInstrument` | TT, LC, SKBDN, ... The list is still growing, so a lookup table rather |
| `PaymentMethod` | How an LC or SKBDN is paid: out of the company's cash, or by drawing on a facility (`FacilityPayment`). |
| `PaymentNumberImport` | One list of payment numbers sent to the import page: who sent it, when, and what each number became (`rows`). |
| `PaymentNumberImportQuerySet` | - |
| `PaymentNumberImportRow` | What one number of an import became: a proposal it went into, a reason it was left out, or why it was refused. |
| `PaymentPreview` | The ERP payments a row writes out (`shown`), and how many the AP has in all (`total`). |
| `PaymentProgress` | Whole percents of an AP's amount that add up to 100: paid, in a batch, and `remaining`, which is neither. |
| `PricedBalance` | One balance a proposal reads, as its card and its submit dialog draw it (`PaymentBatch.opening_balance_priced`). |
| `Project` | Identitas tipis satu kode proyek, dipakai sebagai target link ETL AP. |
| `ProjectSource` | The ERP `project_project` row this `Project` was made from by the AP ETL. |
| `Purged` | What `APEntry.purge_unpayable` took out: the ERP ids of the payments, and whether the AP went with them. |
| `ReviewParticipant` | A person who had a column in the Treasury review of a proposal when it was submitted. |
| `TiePair` | One suggested tie (`APEntry.suggest_ties`): `difference` is what the payment paid above (+) or below (-) the installment and `covers`. |
| `UpasStage` | One stage of the UPAS of a document: the bank pays the seller at `started_on` and the company repays it at `due_on`. |
| `Vendor` | One legal entity an AP pays. Found again by an ERP partner it holds (`sources`) or a name (`aliases`). |
| `VendorAlias` | A name a vendor goes by, so the next file row or ERP payment naming it finds the same vendor. |
| `VendorAnomaly` | Something Treasury found wrong with a vendor, open until a later review closes it. |
| `VendorAnomalyQuerySet` | - |
| `VendorDistinct` | Treasury's answer that two vendors whose names read alike are two vendors, so the pair is not offered again. |
| `VendorErpCode` | A code ERP gave this vendor on a payment (`account_payment.receiver_id`). Metadata, never a key. |
| `VendorReview` | One manual check of a vendor by Treasury: who, when, and what they noted. |
| `VendorSource` | This ERP partner belongs to this vendor. |
| `VendorStanding` | What a vendor's invoices (its APs that are open or paid) stand at: how many of each, and three sums in rupiah. |

| Function | Ringkasan |
| :--- | :--- |
| `aging_start_sql` | The SQL twin of `APEntry.aging_start`: an expression for the day an AP's age counts from. |
| `ranking_order` | The terms the AP list is put in order by, the heaviest first, on the aliases `APEntryQuerySet.ranked` makes. The |
| `rule_in_force` | The row of `rows` (tuples whose first item is the day the rule starts, oldest first) that holds on `day`, None before the first. |
| `weight_tier` | 'low', 'medium' or 'high' for an `APEntry.weight`; None for an AP without one. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `AGE_SCORE_BOUNDS` | - | - |
| `AGING_RULES_KEY` | - | - |
| `AGING_RULES_TTL` | - | - |
| `AWAITING_MATCH` | - | - |
| `COVER_SEARCH` | - | - |
| `DEAD_STATES` | - | - |
| `DISCARD_NOT_PERMITTED` | - | - |
| `DISTINCT_GONE` | - | - |
| `DISTINCT_NOT_PERMITTED` | - | - |
| `DeadlineRule` | - | - |
| `ERP_BILL_SOURCE` | - | - |
| `ERP_PAYMENT_SOURCE` | - | - |
| `GROUP_GONE` | - | - |
| `GROUP_KEYS` | - | - |
| `GROUP_NOT_PERMITTED` | - | - |
| `IDR_SCORE_BOUNDS` | - | - |
| `INSTALLMENTS_OVER_AMOUNT` | - | - |
| `KIND_FILTERS` | - | - |
| `KIND_FILTER_LABELS` | - | - |
| `KIND_HEADING` | - | - |
| `KIND_LABELS` | - | - |
| `KNOWN_STATES` | - | - |
| `LEGACY_IMPORT_SOURCE` | - | - |
| `LINE_CANCELLED_REFUSAL` | - | - |
| `LINE_PAID_REFUSAL` | - | - |
| `MAX_INSTALLMENT_ROWS` | - | - |
| `NUMBERS_SEPARATOR` | - | - |
| `PAID_BY_CASH` | - | - |
| `PAYMENT_KINDS` | - | - |
| `PAYMENT_PREVIEW` | - | - |
| `UNTIED` | - | - |
| `VENDOR_PAIR_GONE` | - | - |
| `VENDOR_PAIR_NOT_PERMITTED` | - | - |
| `VENDOR_PAIR_SAME` | - | - |
| `VENDOR_PAIR_SAME_TEXT` | - | - |
| `WEIGHT_TIER_BOUNDS` | - | - |

### `class account_payable.models.APEntry`

```python
class APEntry
```

**Bases:** `models.Model`

One payable: who is paid, how much, and the document it rests on.

An AP synced from ERP rests on one or more ERP payments (`erp_payments`):
treasury splits a partial payment in two there. Their state says paid or
cancelled (`is_paid`, `APEntryQuerySet`); aging runs from `aging_start`
(`treasury_received_date` or `voucher_date`, by `AgingRule`), and the IDR figure is
converted on read (`amount_idr`) at the rate of `treasury_received_date`,
never stored.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `aging_start` | - | The day this AP's age counts from, or None: by the `AgingRule` of the day it was received. |
| `amount` | - | - |
| `amount_idr` | - | - |
| `audit_prefetch` | - | - |
| `bill_remaining` | - | What ERP says is left to pay on the vendor bills this AP claims, or None. |
| `btd_vers` | - | The BTD/VER numbers in the Check No of this AP's payments, each once, sorted: what vendors quote about it. |
| `currency` | - | - |
| `description` | - | `label` with vendor and amount, to tell one AP from another. |
| `document_number` | - | - |
| `draws_on_facility` | - | Paid by drawing on a facility, so not out of the cash a proposal counts (`PaymentBatch._cash_ids`). |
| `from_erp` | - | Whether any ERP payment stands behind this AP: the count of `with_payment_preview` when the row has it, else a cheap exists query. |
| `instrument` | - | - |
| `is_cancelled` | - | - |
| `is_imported` | - | Made by the LC/SKBDN import: the document, not ERP, decides its amount and vendor. |
| `is_open` | - | - |
| `is_paid` | - | - |
| `is_termin` | - | Whether this AP is paid in pieces: more than one live ERP payment, or more than one installment. |
| `is_unrecognised` | - | - |
| `label` | - | How treasury names this AP on screen: its numbers, else vendor and amount. |
| `number` | - | The one number to label this AP with, '' without any. |
| `numbers` | - | ERP payment numbers, the original first; else the document number. |
| `objects` | - | - |
| `payee_name` | - | Who ERP paid: the vendor's name, else the name of the partner of the first payment that has one, else ''. |
| `payment_preview` | - | `PaymentPreview`: the first `PAYMENT_PREVIEW` ERP payments of this AP and how many it has. |
| `payment_progress` | - | `PaymentProgress` of this AP, or None while it has no amount. Needs `with_payment_progress`. |
| `payment_text` | - | How this LC or SKBDN is paid as a line of a proposal says it (`PaymentMethod.describe`); empty for any other payable. |
| `project_codes` | - | The codes of `projects`, comma-joined; '' without any. Reads through `.all()` for a prefetch. |
| `project_labels` | - | Each of `projects` as the project writes itself, ordered by code; empty without any. Reads through `.all()` for a prefetch. |
| `projects` | - | - |
| `short_label` | - | `label` for a control that names its row: the first number and how many payments follow it, never all of them. |
| `treasury_received_date` | - | - |
| `unpaid_amount` | - | What of `amount` is not paid yet, in the AP's currency, or None while it has no amount. |
| `vendor` | - | - |
| `voucher_date` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `absorb` | Take everything of `other`, a second AP of this AP's LC/SKBDN document and vendor, into this AP and delete it. |
| `absorb_refusal` | Why `other`, a second AP of this AP's LC/SKBDN document and vendor, cannot be taken into this one; None when it can. |
| `age_days` | Whole days since `aging_start`; 0 without it. |
| `amount_idr_from` | `amount` in IDR at the rate of the day treasury received it, else today. |
| `apply_ties` | `by`, who proposes payments (Treasury), ties each of `pairs` (`suggest_ties`), then sizes the installment left to pay. |
| `audit_facts` | What the log keeps of this AP when someone changes or deletes it, as `{field: text}`. |
| `cover_surplus` | Make each posted payment of this AP pay the free installments its surplus covers; returns how many it took. |
| `delete_imported` | `by`, who holds the Delete level of `rbac.LC`, deletes this AP and its installments; returns how many installments went. |
| `deletion_plan` | What deleting this AP takes with it, read once as a `DeletionPlan` for the dialog, the delete and the log row. |
| `deletion_refusal` | `(code, message)` saying why this AP cannot be deleted by hand, or None when it can. Reads, takes no lock. |
| `derive_installments` | Give every live ERP payment without an installment one, within what is still unscheduled. |
| `derive_installments_of_paid` | `derive_installments` for an AP that is paid, which that one refuses. |
| `derive_locked` | `{pk: DerivedInstallments}` of `derive_installments` for each of the payables `ids`, held locked and open. |
| `erp_payment_summary` | What the ERP payments add up to per state, as `ErpStateTotal`s: known states first, then the rest. |
| `keeper_of` | The AP that keeps an LC/SKBDN document which `entries`, APs of one vendor, hold twice; None when a person chooses. |
| `link_payments` | Point each live ERP payment without an installment at a matching one, except those treasury let go of. |
| `link_payments_of` | `link_payments` for each of the payables `ids`: the payments, then the free installments, read once for all of them. |
| `manual_payments` | The payments Treasury recorded outside ERP on this AP's installments (`ManualPayment`). |
| `priority` | Sort key, highest first: `weight`, then IDR amount, then age. No rate sorts last. |
| `proposal_answers` | The reviewers' answers (`LineDecision`) on `proposal_lines`: what leaves a proposal with this AP. |
| `proposal_lines` | This AP's lines in the payment proposals of any stage (`PaymentBatchLine`), by proposal. |
| `purge_unpayable` | Take out of this AP the payments whose stored kind is one of `kinds` (no payable), and the ERP ids in `also` |
| `refresh_amount` | Set `amount` to the sum of the live ERP payments. |
| `schedule_installments` | Create one `Installment` per `(amount, due_date)` in `schedule`; due_date may be None. |
| `schedule_remainders` | `schedule_installments([(amount, None)])` for each AP of `splits`, `{pk: amount}`; returns the installments made, in key order. |
| `scheduled_amount` | What the installments of this AP add up to, each at `settled_amounts`. |
| `set_installments` | Bring this AP's editable installments to `rows`, a list of `(id or None, amount, due_date)`. |
| `settle_posted_payments` | `apply_ties` for the posted payments of this AP that pay nothing: ERP paid them, so they need no confirming. |
| `settled_amounts` | `{installment pk: amount}` of this AP, an installment ERP paid for less than its amount at what was paid. |
| `suggest_ties` | `TiePair`s of live ERP payments that pay nothing and free installments, for treasury to confirm; writes nothing. |
| `to_idr` | `amount` of this AP's currency in IDR at the rate in force on `day`. |
| `unscheduled_amount` | `amount` not yet split into installments, in the AP's own currency. |
| `weight` | Payment priority from 1 to 25: age score times IDR size score, each 1 to 5. |

##### `absorb`

```python
def absorb(other)
```

Take everything of `other`, a second AP of this AP's LC/SKBDN document and vendor, into this AP and delete it.

None when done, else why a person has to settle it, with nothing changed (`absorb_refusal`, or the plans of the
two together being more than this AP's amount). The ERP payments, the installments with the proposal lines,
records and ties that point at them, the claims on vendor bills, the projects and the way of paying move
along; this AP keeps its own header, and the amount of one from ERP is read again from its payments. When this
AP was added here, the installments the sync mirrored for the payments give way to the document's own, as
`instrument_import._adopt` does. One row of the audit log says what went; no person did it, so its actor is
empty.

##### `absorb_refusal`

```python
def absorb_refusal(other)
```

Why `other`, a second AP of this AP's LC/SKBDN document and vendor, cannot be taken into this one; None when it can.

Only what a person made on both and cannot be told apart: the document itself (both were added here), the bank's
terms (one row an AP, which `absorb` moves when this AP has none) typed on both, or two ways of paying that
differ (the same rule). Read only: `absorb` asks again under the locks, and the attention page asks to tell
Treasury what holds the pair.

##### `age_days`

```python
def age_days(today=None)
```

Whole days since `aging_start`; 0 without it.

##### `amount_idr_from`

```python
def amount_idr_from(rates=None)
```

`amount` in IDR at the rate of the day treasury received it, else today.

##### `apply_ties`

```python
def apply_ties(pairs, by)
```

`by`, who proposes payments (Treasury), ties each of `pairs` (`suggest_ties`), then sizes the installment left to pay.

All or none, under the lock of this AP. A pair already tied is skipped, so confirming twice changes
nothing the second time. Each tie follows the rules of `ErpPayment.link_to_installment` (`_refuse_tie`), which
refuses a dead payment and an installment another live payment pays. Works on an AP of any status, as that
does: it is bookkeeping.
The part of an approval a smaller payment left unused is not carried: what the bill still owes goes to
the one installment that is still editable and paid by nothing, or becomes an installment of its own when
none is left (see `_size_unpaid_installment`), and needs approving again. Several such installments are
left as they are, and the answer says so.

##### `audit_facts`

```python
def audit_facts()
```

What the log keeps of this AP when someone changes or deletes it, as `{field: text}`.

##### `cover_surplus`

```python
def cover_surplus()
```

Make each posted payment of this AP pay the free installments its surplus covers; returns how many it took.

For a payment posted for more than the installment it is tied to: ERP paid two installments in one payment,
so there is nothing for Treasury to confirm. It reaches payments that were tied while still a draft (the
suggestion and the Tie list both offer a draft), and a re-issue of a payment that had covered some, which
the sync ties to the installment of the one it replaces and nothing else. Works on an AP of any status.

##### `delete_imported`

```python
def delete_imported(by, expected=None)
```

`by`, who holds the Delete level of `rbac.LC`, deletes this AP and its installments; returns how many installments went.

Atomic. It locks the AP, every proposal that holds one of its lines and its installments, then reads
`deletion_refusal` and `deletion_plan` again under them. `expected` is the plan `token` the person saw in the
dialog: another plan under the lock is refused as `changed_meanwhile` with nothing deleted, so a line, an answer
or a payment nobody was told of never goes. None skips that check.
Its lines leave the proposals at any stage, as `PaymentBatch.remove_lines` takes them out; the other lines of
those proposals stay. The reviewers whose answers went with them are told
(`notifications.answers_dropped_with_ap`). The manual payments on its installments go with it. A line the CEO
already answered goes too, with the answer, as in a proposal that is discarded (`PaymentBatch.discard`), and
the dialog says how many answers are lost. The Delete level of `LC` is the one permission this action asks: the
lines in proposals and the manual payments are part of the payable, so they need no level of `PROPOSALS`
(`md_files/design/33`, principle 2). One row in the audit log says who deleted what, out of which proposals,
with how many answers and which manual payments: the facts are written before the row goes.

##### `deletion_plan`

```python
def deletion_plan()
```

What deleting this AP takes with it, read once as a `DeletionPlan` for the dialog, the delete and the log row.

Its `token` follows the pattern of `PaymentBatch.stale_token`: a digest of the lines, the number of answers, the
manual payments and the installments, so the delete can tell that what the person was shown is what is there.

##### `deletion_refusal`

```python
def deletion_refusal()
```

`(code, message)` saying why this AP cannot be deleted by hand, or None when it can. Reads, takes no lock.

Two refusals and no other. The Delete level of `LC` covers the payables Treasury typed itself (`is_imported`,
the ones that carry an import row); an AP without one, made by the sync or by any other way, is outside that
scope (`not_imported`). An AP with ERP payments cannot go because `ErpPayment.entry` is PROTECT
(`has_erp_payments`), whatever the payment's state. Every other AP goes, with its lines in the proposals of any
stage and the manual payments on it.

##### `derive_installments`

```python
def derive_installments()
```

Give every live ERP payment without an installment one, within what is still unscheduled.

The termin of a payment split in ERP exist there before anyone planned them here.
First every payment is tied to a free installment of its amount; then each one left over
gets an installment of its own amount, no due date, only while `unscheduled_amount` still
holds it, so installments never pass `amount` (an original payment of the whole amount
beside a plan that splits it is skipped, not doubled). Payments left over are counted as
skipped and stay "not linked yet". A payment treasury let go of by hand is left as it is.
Safe to repeat. Refused like `schedule_installments` when the AP is not open.

What is made here carries an `InstallmentSource` naming its payment, which is how the sync
tells it from a plan treasury wrote: it follows the payment's amount (`_follow_payments`)
and goes when the payment dies before a batch took it. A payment that already has one made
for it is skipped, so a second one never claims the same payment.

The sync derives a chunk of payables with the same rules at once (`derive_locked`), and this is the chunk of one.

##### `derive_installments_of_paid`

```python
def derive_installments_of_paid()
```

`derive_installments` for an AP that is paid, which that one refuses.

The sync leaves a paid AP without a plan (`APEntryLoader._derive_installments`), so a payment first read
as posted has no installment, and a recorded payment proposal needs one per payment. Treasury's list names
those payments, so the importer asks for them here, per AP. Every live payment of a paid AP is posted, so
giving all of them an installment is giving the listed ones theirs.

##### `derive_locked`

```python
def derive_locked(ids, follow=True)
```

`{pk: DerivedInstallments}` of `derive_installments` for each of the payables `ids`, held locked and open.

Every payable is read once and the changes are written in blocks, so the statements do not follow the number of
payables or of payments. The rows left are the ones a call per payable in key order leaves. A payable that
depends on another of `ids` (a payment tied to the installment of another payable, or one that also pays it)
is derived alone, after the ones before it, so it reads what they left.

##### `erp_payment_summary`

```python
def erp_payment_summary(untied=False)
```

What the ERP payments add up to per state, as `ErpStateTotal`s: known states first, then the rest.

One grouped query whatever the number of payments, so an AP with
hundreds of them is summarised without reading them. `untied` counts
only the payments that pay no installment.

##### `keeper_of`

```python
def keeper_of(entries)
```

The AP that keeps an LC/SKBDN document which `entries`, APs of one vendor, hold twice; None when a person chooses.

The only one added here (`is_imported`) wins, since the document sets its amount and vendor; two added here are for
a person. With none added here the one a person made something on (the bank's terms, a way of paying) wins, then
the AP holding the oldest ERP payment, the lowest pk on a tie, as the sync files a new payment under the AP of
an older one (`APEntryLoader._place_termins`).

##### `link_payments`

```python
def link_payments()
```

Point each live ERP payment without an installment at a matching one, except those treasury let go of.

A payment synced before treasury scheduled this AP had nothing to link
to then, and only its turn to paid would link it later: until then an
AP without termin read "Not linked yet".

##### `link_payments_of`

```python
def link_payments_of(ids)
```

`link_payments` for each of the payables `ids`: the payments, then the free installments, read once for all of them.

What `ErpPayment.link_installment` does for one payment, done for all of them: an installment tied here is no
longer free for the payments after it, of the same payable. A payment is tied only to an installment of its own
payable, so one payable never changes what another finds free.

##### `manual_payments`

```python
def manual_payments()
```

The payments Treasury recorded outside ERP on this AP's installments (`ManualPayment`).

##### `priority`

```python
def priority(rates=None, today=None)
```

Sort key, highest first: `weight`, then IDR amount, then age. No rate sorts last.

##### `proposal_answers`

```python
def proposal_answers()
```

The reviewers' answers (`LineDecision`) on `proposal_lines`: what leaves a proposal with this AP.

##### `proposal_lines`

```python
def proposal_lines()
```

This AP's lines in the payment proposals of any stage (`PaymentBatchLine`), by proposal.

##### `purge_unpayable`

```python
def purge_unpayable(kinds, also=(), notice=None)
```

Take out of this AP the payments whose stored kind is one of `kinds` (no payable), and the ERP ids in `also`
(payments the sync files again on their own, `notice` telling the reviewers who lose an answer why), and the AP when
nothing else is on it; `Purged` says what went.

The sync's way of making the ledger what its rules make of ERP. An AP that holds only such payments goes whole,
with the installments made for them; one that holds a payable too loses only them, and its amount is the sum of
what is left (`refresh_amount`). Their lines leave the proposals not submitted yet
(`PaymentBatchLine.take_out_unsubmitted`), and the reviewers are told of the answers they lose. Held, and left
as it is: a line of a submitted proposal or a payment Treasury recorded on an installment made for the payment,
an installment of Treasury's own plan on an AP that would be empty, and an AP added here (`is_imported`). One
row of the audit log says which AP went and what it held; no person did it, so its actor is empty.

##### `refresh_amount`

```python
def refresh_amount()
```

Set `amount` to the sum of the live ERP payments.

A split keeps the payable whole; a cancelled piece or a reversed
payment drops out, so a reversal plus its re-issue counts once. All
dead: 0. An AP without ERP payments keeps its own amount, and so does
an imported document: its debits in ERP pay it, they do not size it.

##### `schedule_installments`

```python
def schedule_installments(schedule)
```

Create one `Installment` per `(amount, due_date)` in `schedule`; due_date may be None.

The cap "installments of one AP never exceed `amount`" spans
rows, so a CHECK constraint cannot hold it. The row lock on this AP
serializes two treasury sessions splitting the same payable.

##### `schedule_remainders`

```python
def schedule_remainders(splits)
```

`schedule_installments([(amount, None)])` for each AP of `splits`, `{pk: amount}`; returns the installments made, in key order.

Refuses what the call per AP refused, for the first AP in key order that it refuses. The APs are locked together,
in key order, and read once, so the statements do not follow the number of APs.

##### `scheduled_amount`

```python
def scheduled_amount()
```

What the installments of this AP add up to, each at `settled_amounts`.

##### `set_installments`

```python
def set_installments(rows, by=None)
```

Bring this AP's editable installments to `rows`, a list of `(id or None, amount, due_date)`.

A row with an id updates that installment, one without is new, and an
editable installment missing from `rows` is deleted, except one on a line
of a draft-phase proposal (when `by` may propose payments), which is updated in place and refused when
missing. A changed amount or due date drops the reviewer's decisions on its line (`PaymentBatchLine.figures_changed`).
Installments that are not editable are never touched: naming one raises,
and they still count toward the cap "installments never exceed `amount`".
More than `MAX_INSTALLMENT_ROWS` rows are refused before anything is read or written.

##### `settle_posted_payments`

```python
def settle_posted_payments(by, only=None)
```

`apply_ties` for the posted payments of this AP that pay nothing: ERP paid them, so they need no confirming.

For a list of payment numbers Treasury sends (`services.batch_import`), whose posted payments are money out
already; `only` is the numbers on the list, and another posted payment is left for the AP's page. A payment
not posted is left there too, where its tie waits for Treasury.

##### `settled_amounts`

```python
def settled_amounts()
```

`{installment pk: amount}` of this AP, an installment ERP paid for less than its amount at what was paid.

##### `suggest_ties`

```python
def suggest_ties(only=None)
```

`TiePair`s of live ERP payments that pay nothing and free installments, for treasury to confirm; writes nothing.

For what the exact-amount match leaves out (`link_payments`): ERP paid 40 of a plan of 30 and 70, or only
one payment of two exists yet. An equal amount comes first, as that match would tie it; then a posted payment
before one not posted, since its money is out; then the installment the CEO approved, then one in a batch
still open, then the rest (`_free_installments`), the nearest amount first in each. A posted payment with no
free installment left may take one a payment not posted holds badly (`_loose_installments`). One posted for
more than its installment also pays the free installments the rest covers (`TiePair.covers`). A payment
treasury let go of by hand is left out, a payment that pays an installment stays where it is, and one
installment is offered to one payment. Ordered by payment. `only` are the payment numbers to consider, when
a caller works on a list.

##### `to_idr`

```python
def to_idr(amount, day, rates=None)
```

`amount` of this AP's currency in IDR at the rate in force on `day`.

None when the currency has no rate at all: the caller shows that no
rate exists instead of a foreign amount labelled as rupiah. `rates`
(a `currency.rates.RateBook`) saves the queries per call when
converting many amounts.

##### `unscheduled_amount`

```python
def unscheduled_amount(installments=None)
```

`amount` not yet split into installments, in the AP's own currency.

`installments` is every installment of this AP when the caller already holds them (a prefetch), so a list of
APs costs no query per row (the AP Agent's feed reads 18,500); without it, one query. The write paths call it
on the row `_lock_open` read again, so they get the database's own figure under the lock. An installment ERP
paid for less than its amount counts at what was paid: the rest is owed, and a payment that comes for it
has room. The prefetch form counts every installment at its amount.

##### `weight`

```python
def weight(rates=None, today=None)
```

Payment priority from 1 to 25: age score times IDR size score, each 1 to 5.

Computed on read like `amount_idr`, since the age grows every day.
None when the amount has no rate to IDR.

### `class account_payable.models.APEntryProject`

```python
class APEntryProject
```

**Bases:** `models.Model`

One project an AP is charged to.

A through model of its own although it holds nothing else yet: a
per-project share of the amount is the plausible next need, and Django
cannot add `through=` to an M2M that already exists. Until then the share
is even and computed on read, never stored.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `entry` | - | - |
| `objects` | - | - |
| `project` | - | - |

### `class account_payable.models.APEntryQuerySet`

```python
class APEntryQuerySet
```

**Bases:** `GuardedQuerySet`

Paid, cancelled, unrecognised and open follow how the AP's money went out.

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

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `addable` | The open APs that can still go into a batch: part of `amount` not split into installments, or a free installment. |
| `cancelled` | Every ERP payment dead. Not an imported document: it stays owed when a payment of it dies. |
| `imported` | APs the LC/SKBDN import made: the document, not ERP, decides their amount and vendor. |
| `open` | - |
| `opened` | LC and SKBDN the bank has opened: the ones with a row of `InstrumentTerms`. |
| `paid` | - |
| `paid_since` | Paid APs whose money moved at or after the moment `since`. |
| `ranked` | Highest `APEntry.priority` first, ties to the newest `pk`: the order of the AP list, worked out in the database. |
| `standing_by_vendor` | `{vendor id: VendorStanding}` of the open and paid APs this queryset keeps that have a vendor. |
| `sum_by_day` | `unpaid_plan` summed per day, as `unpaid_by_day` returns it. |
| `unopened` | LC and SKBDN still outstanding: no row of `InstrumentTerms` yet. |
| `unpaid_by_day` | `({day: IDR}, skipped)`: what the open APs here still owe, on the day it is planned. |
| `unpaid_plan` | `(now, planned, skipped)`: `unpaid_by_day` row by row, before it is summed per day. |
| `unrecognised` | - |
| `with_approved_amount` | Annotate `approved_amount`: the part of `amount` approved for payment. |
| `with_first_batched_at` | Annotate `first_batched_at`: when an installment of the AP was first submitted in a batch, or None. |
| `with_group_keys` | Annotate what the AP list groups by: `payment_kind` (`with_payment_kind`), `kind_rank` (its place in |
| `with_idr` | Alias `idr_figure`, the amount in IDR at the rate of the day treasury received it (else `today`), and `idr_missing`, 1 for an AP whose currency has no rate. |
| `with_idr_progress` | Alias `idr_paid` and `idr_remaining`, what `with_payment_progress` calls `paid_amount` and `remaining_amount` in IDR, |
| `with_idr_standing` | Each AP with its three rupiah figures as plain values: `figure` (billed), `paid_figure` and `left_figure`, and `lacking`, 1 when the AP has no rate for any of them. |
| `with_imported` | Annotate `imported_flag` with the rule of `imported`; `APEntry.is_imported` answers from it when it is there. |
| `with_number_text` | Alias `number_text`: what `APEntry.number` joins (the numbers of its ERP payments, else its document number), so |
| `with_payment_kind` | Annotate `payment_kind`: the ending of vendor code its ERP payments carry, one of `PAYMENT_KINDS`. |
| `with_payment_numbers` | Annotate `payment_numbers`: what `APEntry.numbers` lists of the payments, joined by `NUMBERS_SEPARATOR`. |
| `with_payment_preview` | Annotate `erp_payment_count` and `first_payment_number`, and load the first `PAYMENT_PREVIEW` payments into `first_payments`. |
| `with_payment_progress` | Annotate `paid_amount` and `batched_amount`, in the AP's currency, for `APEntry.payment_progress`. |
| `with_payment_status` | Annotate `payment_status`: 'open', 'paid', 'cancelled' or 'unrecognised', for every row in one query. |

##### `addable`

```python
def addable()
```

The open APs that can still go into a batch: part of `amount` not split into installments, or a free installment.

The rule of `views._addable`, asked of a whole filter in one query and without loading an installment.

##### `cancelled`

```python
def cancelled()
```

Every ERP payment dead. Not an imported document: it stays owed when a payment of it dies.

##### `imported`

```python
def imported()
```

APs the LC/SKBDN import made: the document, not ERP, decides their amount and vendor.

##### `open`

```python
def open()
```

##### `opened`

```python
def opened()
```

LC and SKBDN the bank has opened: the ones with a row of `InstrumentTerms`.

##### `paid`

```python
def paid()
```

##### `paid_since`

```python
def paid_since(since)
```

Paid APs whose money moved at or after the moment `since`.

An AP paid through ERP counts by the last change ERP made to one of its
payments (`erp_changed_at`), not by the day the payment turned posted
(`ErpPayment.posted_on`, which ERP keeps only in its status log): one
touched later, at a reconciliation say, falls in the window too, and
one ERP never stamped falls in none. An AP paid outside ERP counts by
the day treasury recorded it paid (`ManualPayment.paid_on`). It answers "when did the money move", which is not
"when did the payment turn posted" (`posted_on`): a payment touched later still moves it, and the payments the log
has no posting for (`posted_on` empty) would fall out of the window.

##### `ranked`

```python
def ranked(today)
```

Highest `APEntry.priority` first, ties to the newest `pk`: the order of the AP list, worked out in the database.

The arithmetic of `APEntry.weight`, `amount_idr_from` and `age_days`, written in SQL so that no AP is loaded to be
sorted: the database sorts and only the ids come back, which `list_memory` keeps. The IDR figure is the one
`with_idr` works out. `RankedOrderTests` checks that the two orders agree.

##### `standing_by_vendor`

```python
def standing_by_vendor(today)
```

`{vendor id: VendorStanding}` of the open and paid APs this queryset keeps that have a vendor.

The one place what a vendor is billed, has been paid and is still owed is added up: the vendor list, a vendor's
page and the approval matrix all read it, so a vendor reads the same three figures on each. Each is the sum of
the AP list's own column (`with_idr` and `with_idr_progress`, per AP, at the rate of the day it was received);
an alias cannot be summed as it is, so each is named in an annotation first. An AP ERP cancelled, or whose
payments the sync does not recognise, is neither open nor paid and is left out. An AP that lacks the rate for
any of the three (`_no_rate`, the flags `with_idr` and `with_idr_progress` carry) is counted once in `no_rate`.
DEBT: this runs the rate subqueries of `idr_amount` three times and the payment sums over every open and paid AP it
keeps, and its cost on Postgres at the size of prod is unmeasured, as for the AP list (marked on its Amount (IDR)
column). A Server-Timing reading of the vendor list and of the approval matrix (which reads it for the vendors of
the lines it draws) on staging, then a lateral join if it dominates, removes it.

##### `sum_by_day`

```python
def sum_by_day(plan, today)
```

`unpaid_plan` summed per day, as `unpaid_by_day` returns it.

##### `unopened`

```python
def unopened()
```

LC and SKBDN still outstanding: no row of `InstrumentTerms` yet.

##### `unpaid_by_day`

```python
def unpaid_by_day(today, rates)
```

`({day: IDR}, skipped)`: what the open APs here still owe, on the day it is planned.

Unpaid is `amount` less what went out, by the rule of `_status`: live
posted ERP payments, or for an AP without ERP payments the installments
treasury recorded paid. An unpaid installment due after `today` lands on
its due date; the rest (overdue, or not split into installments yet) is
owed now and lands on tomorrow, the first day a projection counts.
`skipped` counts APs whose currency has no rate to IDR at all.

Three queries of plain tuples whatever the number of APs: the open
filter runs once, and no model instance is built.

##### `unpaid_plan`

```python
def unpaid_plan(today, rates)
```

`(now, planned, skipped)`: `unpaid_by_day` row by row, before it is summed per day.

`now` is `{AP pk: IDR}` owed now, which lands on tomorrow; `planned` is
`{installment pk: (due date, IDR)}` for each unpaid installment due after
`today`, capped at what its AP still owes. The AP Agent lists these rows
behind its cash-out figures, so a figure and its rows add up alike.

##### `unrecognised`

```python
def unrecognised()
```

##### `with_approved_amount`

```python
def with_approved_amount()
```

Annotate `approved_amount`: the part of `amount` approved for payment.

An approved installment ERP paid for less counts at what was paid: the rest was not carried (see
`APEntry.apply_ties`), so the AP is not approved for it.

##### `with_first_batched_at`

```python
def with_first_batched_at()
```

Annotate `first_batched_at`: when an installment of the AP was first submitted in a batch, or None.

A recorded batch is not a submission: it was made after the money went out, so a payment ERP moved later
is not one that dodged the approval it never had.

##### `with_group_keys`

```python
def with_group_keys()
```

Annotate what the AP list groups by: `payment_kind` (`with_payment_kind`), `kind_rank` (its place in
`PAYMENT_KINDS`, so the groups come as a list names them) and `project_group` (the codes of the AP's projects,
joined in the order the database gives them, NULL for an AP without one so that it comes last).

`project_group` only brings the APs of one set of projects together in the order of the list. The heading of
the group is written from the AP's projects as its cell writes them (`project_labels`), not read from this
column; the two tell the same groups apart, since two APs have the same text exactly when they hold the same
projects.

Three columns of the one query that orders the list. The page's rows need only `payment_kind` for their heading
rows (`with_payment_kind`): no query of its own per row. `kind_rank` is a second `CASE` over the same `EXISTS`
as `payment_kind`: the database does not share them, so a list ordered by kind evaluates them twice per AP.

##### `with_idr`

```python
def with_idr(today)
```

Alias `idr_figure`, the amount in IDR at the rate of the day treasury received it (else `today`), and `idr_missing`, 1 for an AP whose currency has no rate.

The one place the database works out the figure a list prints as "Amount (IDR)" (`APEntry.amount_idr_from` in
Python): the ranking orders by it and the sums under a table add it up, so the two cannot name different
rules. Rounded to cents per AP as `to_idr` does, but half away from zero where `to_idr` rounds half to even, so
a sum may stand a cent or so from the sum of what the rows print (the DEBT in `ranked`).
An AP with no amount has no figure and is not missing one (`idr_missing` is 0 for it); a table that adds up
`idr_figure` without `idr_missing` says nothing of the APs that have no rate.

##### `with_idr_progress`

```python
def with_idr_progress()
```

Alias `idr_paid` and `idr_remaining`, what `with_payment_progress` calls `paid_amount` and `remaining_amount` in IDR,
and `idr_paid_missing` and `idr_remaining_missing`, 1 for an AP with such an amount that has no rate.

Read after `with_idr` and `with_payment_progress`, which it needs: the same rate, on the same day, rounded as
`idr_figure` is, so the three columns of a list stand in one rule. An amount of nothing needs no rate, and is not
missing one.

##### `with_idr_standing`

```python
def with_idr_standing(today)
```

Each AP with its three rupiah figures as plain values: `figure` (billed), `paid_figure` and `left_figure`, and `lacking`, 1 when the AP has no rate for any of them.

The rule of `standing_by_vendor` for one AP, so the sum of a vendor's APs and the figures of one AP read the same columns
(`with_idr`, `with_payment_progress`, `with_idr_progress`).

##### `with_imported`

```python
def with_imported()
```

Annotate `imported_flag` with the rule of `imported`; `APEntry.is_imported` answers from it when it is there.

##### `with_number_text`

```python
def with_number_text()
```

Alias `number_text`: what `APEntry.number` joins (the numbers of its ERP payments, else its document number), so
a list can be put in order by the number it prints. A subquery over the payments of each AP, worked out only by a
query that orders by it.

##### `with_payment_kind`

```python
def with_payment_kind()
```

Annotate `payment_kind`: the ending of vendor code its ERP payments carry, one of `PAYMENT_KINDS`.

'AD' or 'AS' when every marked payment ends so, 'both' when the AP holds one of each, '' when none does
(`VendorErpCode.mark`; Treasury reads AD as usually goods and AS as usually services). Worked out from all
payments of the AP, not the few a row writes (`with_payment_preview`). Asked again of a queryset that already
carries it, it adds nothing: a second one would put its four `EXISTS` in the query twice.

##### `with_payment_numbers`

```python
def with_payment_numbers()
```

Annotate `payment_numbers`: what `APEntry.numbers` lists of the payments, joined by `NUMBERS_SEPARATOR`.

One text per AP, so a page naming thousands of APs, or one AP of hundreds of payments, reads no payment
row. Empty when no payment of the AP has a number.

##### `with_payment_preview`

```python
def with_payment_preview(shown=PAYMENT_PREVIEW)
```

Annotate `erp_payment_count` and `first_payment_number`, and load the first `PAYMENT_PREVIEW` payments into `first_payments`.

A row that writes two numbers and a "+N more" need not read all of an AP's payments, and
a page of 25 APs with 300 each would. Read through `APEntry.payment_preview` and
`APEntry.short_label`; the first number is its own column because the two loaded payments
may both have none while a later one does, which is the number `APEntry.label` starts with.

`shown` is what a page that writes fewer numbers passes to `PaymentPreview.capped`: then only the
payments the cap keeps are loaded, `shown` of them, or all of them when that is one more.

##### `with_payment_progress`

```python
def with_payment_progress()
```

Annotate `paid_amount` and `batched_amount`, in the AP's currency, for `APEntry.payment_progress`.

Paid is what went out by the rule of `_status`: the posted ERP payments, or for an AP
without ERP payments the installments treasury recorded paid. Batched is what sits in a
batch still open or approved by the finalizer and is not paid: the installments of
`InstallmentQuerySet.locked`, less those a payment realizes.

DEBT: an installment recorded paid by hand on an AP that also has ERP payments counts as
neither paid nor batched, so it reads as remaining until ERP posts its debit. Recording one
is refused once an ERP payment exists, so only a debit that arrives afterwards makes it.
Counting a manual payment as paid unless an ERP payment realizes the installment removes it.

##### `with_payment_status`

```python
def with_payment_status()
```

Annotate `payment_status`: 'open', 'paid', 'cancelled' or 'unrecognised', for every row in one query.

The conditions are disjoint, so their order does not matter; `APEntry._status` returns
the annotation when it is there.

### `class account_payable.models.APEntrySource`

```python
class APEntrySource
```

**Bases:** `ERPSourceBase`

A vendor bill an `APEntry` from ERP pays, other than the ERP payments that made it.

`ERP_BILL_SOURCE` records a vendor bill (`source_id` is `account_move.id`)
that the live payments of an AP from ERP pay. The unique constraint makes it
one AP per bill, and the plain FK lets one AP hold several bills, since one
payment may pay two. Written once by the sync (`APEntryLoader._claim_bills`)
and moved only when two APs of one document are joined (`APEntry.absorb`): it says which AP took the bill, not
where ERP links it now.
What ERP says is left on the bill hangs on the claim as `BillRemaining`.

APs from ERP are still recognised by their `ErpPayment` rows, not by a row
here: one ERP payment belongs to exactly one AP, and one AP may hold
several, which is the opposite of what this table used to model with
`split_index` (dropped in 0019). An AP an import made is marked by
`ImportedDocument` instead; its rows here (`LEGACY_IMPORT_SOURCE`, with the
AP's own pk as `source_id`) moved there in migration 0044, except on the
APs it could not key, which keep theirs (`APEntryQuerySet.imported`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `entry` | - | - |

### `class account_payable.models.AgingRule`

```python
class AgingRule
```

**Bases:** `models.Model`

From `starts_on` until the next row starts, an AP received in that stretch ages from `column`.

Treasury moved the start of aging from the day it received the document to the voucher date on a day this table is
told: one row for the new rule, and the rule before it ends where the new one starts. A row has no end of its own,
so rows can neither overlap nor leave a gap, and two rows on one day are refused, since neither reader breaks a
tie. The day an AP is compared with is
the day treasury received it, not its voucher day: every ERP AP has the first and 846 of 54,741 payments lack the
second, and a document received after the change belongs to the new rule whatever its voucher says. An AP received
before the first row, one with no received day, and an empty table age from the day treasury received it
(`DEFAULT_FIELD`), so a table without rows changes nothing; to age from the receipt day again after a voucher rule,
add a row for `received`. A rule that holds from the beginning starts on `0001-01-01`, the first day there is.

`APEntry.aging_start` reads the rows in Python and `aging_start_sql` in SQL; `COLUMN_FIELDS` is the one place that
says which `APEntry` field each choice means, and no other code names the two fields to age.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `COLUMN_FIELDS` | - | - |
| `DEFAULT_FIELD` | - | - |
| `column` | - | - |
| `starts_on` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `field_for` | The `APEntry` field an AP received on `received` ages from; the received day without one or without a rule. |
| `timeline` | `[(starts_on, column)]`, oldest first, one read kept for `AGING_RULES_TTL`. |

##### `field_for`

```python
def field_for(received)
```

The `APEntry` field an AP received on `received` ages from; the received day without one or without a rule.

##### `timeline`

```python
def timeline()
```

`[(starts_on, column)]`, oldest first, one read kept for `AGING_RULES_TTL`.

### `class account_payable.models.AnswerDeadline`

```python
class AnswerDeadline
```

**Bases:** `models.Model`

When the column of a role in the approval matrix must have answered: `days` whole days after the day the proposal was submitted, at `cutoff`.

A row with a `role` is that role's rule; a row without one is the rule of every role that has none of its own in
force. From `starts_on` until the next row of the same `role` starts, a proposal submitted in that stretch is due by
this row; the proposals already in the matrix when a row starts keep the rule they were submitted under, but a row that
is changed or deleted changes the deadline of every proposal that was submitted under it. A role
with no row in force and no row without a role, and a day before the first row, have no deadline and nobody is late.
A person who holds several roles is due at the earliest of theirs. This is the one place that says what late means:
the deadline table, the glow in the matrix and the notices all read `due_for`. Times are read in the local zone.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `cutoff` | - | - |
| `days` | - | - |
| `role` | - | - |
| `starts_on` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `due_for` | `(due_at, rule)` for a column held by `role_ids` of a proposal submitted at `submitted_at`: the earliest of |
| `rules` | `{role pk or None: [DeadlineRule]}`, oldest first. |

##### `due_for`

```python
def due_for(submitted_at, rules, role_ids=())
```

`(due_at, rule)` for a column held by `role_ids` of a proposal submitted at `submitted_at`: the earliest of
the moments the roles are due, and the row of `rules` that gave it. `(None, None)` when no rule covers it.

`rules` is `AnswerDeadline.rules()`, for a caller asking about many columns.

##### `rules`

```python
def rules()
```

`{role pk or None: [DeadlineRule]}`, oldest first.

### `class account_payable.models.AnswerPlan`

```python
class AnswerPlan
```

**Bases:** `NamedTuple`

What answering a set of lines one way does to one person's column (`PaymentBatch.answer_plan`).

`total` lines are in scope. Of them `fresh` have no answer yet, `changed` hold the opposite answer and are
rewritten, `same` already hold this answer and stay untouched, and `skipped` are lines ERP paid or cancelled that
an approval cannot touch (`decide` refuses them). An answer with a remark also rewrites the remark of the `same`
lines whose remark differs, which are then `reworded` and no longer `same`. `token` digests the set and what each
line holds now, the remark it holds included: posted back, it makes the click write what the person read.
`write` are the lines written.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `changed` | `int` | - |
| `covered` | - | The lines that hold this answer when it is done: all but the ones skipped. |
| `fresh` | `int` | - |
| `reworded` | `int` | - |
| `same` | `int` | - |
| `skipped` | `int` | - |
| `token` | `str` | - |
| `total` | `int` | - |
| `write` | `tuple` | - |
| `writes` | - | - |

### `class account_payable.models.AppliedTies`

```python
class AppliedTies
```

**Bases:** `NamedTuple`

What `APEntry.apply_ties` did: payments tied, what became of the resize (`RESIZE*`), and the new amount when `RESIZED` or `REMAINDER`.

`covered` counts the installments posted payments also paid.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `covered` | `int` | - |
| `resize` | `str` | - |
| `resized_to` | `Decimal \| None` | - |
| `tied` | `int` | - |

### `class account_payable.models.ApprovalSeat`

```python
class ApprovalSeat
```

**Bases:** `models.Model`

Where the people who hold `role` stand among the columns of the payment approval matrix, from the left.

The order is the lead's to set and is the same for every batch, so it is a row per role here, not a column of
the batch or of `Role`, which every app shares. A role with no row stands after those that have one. Whoever
finalizes is the last column whatever is written here. A person with several roles stands where the lowest of
their positions says.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `position` | - | - |
| `role` | - | - |

### `class account_payable.models.AskedPaymentNumber`

```python
class AskedPaymentNumber
```

**Bases:** `models.Model`

A payment number a sync run for numbers read from ERP and loaded, remembered for `WINDOW`.

A number the sync never files (a transfer, a bank fee) comes back unfound on every paste of a list that holds it,
and asking again each time would start a sync per paste. The run writes the row after it has loaded, so a run that
failed or was cut off leaves its numbers free to ask again. Every worker reads this table, which a cache held by
one process does not give. `record` deletes the rows past the window, so the table holds an hour at most.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `NUMBER_LENGTH` | - | - |
| `WINDOW` | - | - |
| `asked_at` | - | - |
| `number_payment` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `asked_within_window` | The set of `numbers` a run read from ERP less than `WINDOW` ago. |
| `record` | Note that a run read `numbers` from ERP now, and drop the rows that have left the window. |

##### `asked_within_window`

```python
def asked_within_window(numbers)
```

The set of `numbers` a run read from ERP less than `WINDOW` ago.

##### `record`

```python
def record(numbers)
```

Note that a run read `numbers` from ERP now, and drop the rows that have left the window.

A token longer than any payment number is left out: no ERP payment carries it, and the column would refuse it.

### `class account_payable.models.BankSnapshot`

```python
class BankSnapshot
```

**Bases:** `models.Model`

A snapshot of what a bank says as of a day, written by a person from the list Treasury received from it (an upload
or a paste, never worked out by code): its facility (left out when whoever wrote it does not know it), the day it
holds, and who wrote it and when.

Two lists of one facility on one day are allowed; the newest (`as_of`, then `id`) stands, as with `FacilityLimit`.
A subclass names its lines by a reverse relation called `lines`, which `standing_on` reads: a list with no line
says nothing, so it neither stands nor replaces an older one.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `KIND` | - | - |
| `as_of` | - | - |
| `entered_at` | - | - |
| `entered_by` | - | - |
| `facility` | - | - |
| `facility_label` | - | The facility's label (name and currency), or the words for a list written by someone who did not give one. |
| `writer` | - | Who wrote it, as a name; empty once that account is gone. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `standing_on` | The list that stands for each facility on `day` (today): its newest dated no later than `day`, the latest |

##### `standing_on`

```python
def standing_on(day=None)
```

The list that stands for each facility on `day` (today): its newest dated no later than `day`, the latest
`as_of` and on that day the highest `id`. A facility whose lists are all dated after `day` has none yet.

A list with no line says nothing about what the bank is owed, so it neither stands nor replaces an older list:
deleting the last line of a list leaves the list for its own delete, and the older list stands again.

The one place that says which list stands, as `OpeningBalance.standing_on` does for balances and
`FacilityLimit.standing_in` for limits; whatever reads the lists for what is wrong with them reads these and no
other, since a list that was replaced is no longer what the bank says the company owes, and one dated ahead is
not yet.

Three readers do not use it: the SCF mark of an AP (`services.scf`, `marks` and `would_lose`) and what a facility
has used (`services.facility_usage`) need the lists a newer one replaced, and the count of lists with no facility
(`services.facility_usage.without_facility`) counts every one of them; see there.

### `class account_payable.models.BillRemaining`

```python
class BillRemaining
```

**Bases:** `models.Model`

What ERP says is left to pay on one vendor bill an AP claims (`account_move.amount_residual`, "Amount Due").

It hangs on the claim because it is a fact of the bill the claim stands for, and it changes with every payment
ERP posts while the claim is written once. Only `APEntryLoader._record_bill_remaining` writes it; a bill whose
figure ERP leaves empty has no row.

DEBT: nothing in the database stops a row on a claim that is not a vendor bill, since a CHECK cannot read
another table. The sync cannot make one (its pass reads only the claims of `ERP_BILL_SOURCE`, and those are made
only from vendor bills), so this is about a writer added later. A trigger, or a test that walks every row, removes it.
DEBT: the figure is in the bill's own currency and is shown in the AP's. They matched on every bill of a sample
of 472 (9 Oct 2026) but one. Reading the bill's `currency_id` and keeping the row only when it equals the AP's
removes it.
DEBT: the window does not say when ERP's figure was read, so one from before the last posting looks current
until the next sync. A read time on this row, shown beside the line, removes it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `claim` | - | - |

### `class account_payable.models.Btd`

```python
class Btd
```

**Bases:** `models.Model`

A BTD number as the bank's Obligo list quotes it, kept once however it is spelled.

`number` is the folded spelling (`btd_key`), so `0012/VER/VIII/2026` and `12/VER/08/26` are one row. Rows are made
on first use (`named`), never by migration.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `number` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `drop_unused` | Delete, of the numbers `pks`, those no line has any more: what a deleted line or list leaves behind. Only the |
| `named` | - |

##### `drop_unused`

```python
def drop_unused(pks)
```

Delete, of the numbers `pks`, those no line has any more: what a deleted line or list leaves behind. Only the
numbers the deleted lines had, so a number another paste has just read is not swept from under it. A number is
made again the moment a line names it, so nothing is lost by it.

##### `named`

```python
def named(text)
```

### `class account_payable.models.CurrencyPosition`

```python
class CurrencyPosition
```

**Bases:** `NamedTuple`

One currency of a proposal column: what it approves in that currency and what is left of that currency's cash.

`balance` is None when the proposal rests on no balance at all (`PaymentBatch.currency_positions_for`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `approved` | `Decimal` | - |
| `balance` | `Decimal \| None` | - |
| `prefix` | - | How a screen writes the currency before an amount: `Rp` for rupiah, else the symbol. |
| `symbol` | `str` | - |

### `class account_payable.models.DecidersProgress`

```python
class DecidersProgress
```

**Bases:** `NamedTuple`

How far the columns that decide before the final one are (`PaymentBatch.deciders_progress`).

`people` are theirs, `answered` how many of them have answered every line. With none there is nothing to wait for.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `answered` | `int` | - |
| `done` | - | - |
| `people` | `list` | - |
| `total` | - | - |

### `class account_payable.models.DeletionPlan`

```python
class DeletionPlan
```

**Bases:** `NamedTuple`

What deleting an AP takes with it (`APEntry.deletion_plan`), read once for the dialog, the delete and the log row.

`lines` are its `PaymentBatchLine`s with their proposal, `answers` the `(user id, proposal id)` of every answer on
them, `manual_payments` the `ManualPayment`s on its installments with the installment and who recorded them. The
`token` changes when any of those, or the AP's installments, changes.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `answers` | `tuple` | - |
| `lines` | `tuple` | - |
| `manual_payments` | `tuple` | - |
| `manual_total` | - | What the manual payments add up to, in the AP's own currency. |
| `proposals` | - | The proposals the lines leave, as ids in ascending order. |
| `token` | `str` | - |

### `class account_payable.models.DerivedInstallments`

```python
class DerivedInstallments
```

**Bases:** `NamedTuple`

What `APEntry.derive_installments` did: installments made, payments tied to one that already existed, payments left without, installments that took their payment's new amount.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created` | `int` | - |
| `linked` | `int` | - |
| `resized` | `int` | - |
| `skipped` | `int` | - |

### `class account_payable.models.DiscardRefusal`

```python
class DiscardRefusal
```

**Bases:** `NamedTuple`

Why a person may not discard a proposal (`PaymentBatch.discard_refusal_for`): the `code` of the refusal and its sentence.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | `str` | - |
| `text` | `str` | - |

### `class account_payable.models.ErpChangesApplied`

```python
class ErpChangesApplied
```

**Bases:** `NamedTuple`

What `PaymentBatch.apply_erp_changes` did: the batch it recorded (None when no line was paid) and the line counts.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `recorded` | `PaymentBatch \| None` | - |
| `recorded_count` | `int` | - |
| `removed_count` | `int` | - |

### `class account_payable.models.ErpPartner`

```python
class ErpPartner
```

**Bases:** `models.Model`

An ERP `res_partner` that received a payment, with the name and tax number ERP gives it.

One row per partner, whatever it is: a company, a person of PT PAL, a bank, an agency. What it is lives in a
table of its own that points here, one per kind that has data of ours (`VendorSource` for vendors), so this
table gains no column or nullable foreign key per kind.

The name is kept because pages name the payee of a payment and cannot ask ERP while they draw. This is the
one copy of `res_partner` the app keeps: three columns, only of the partners paid, filled and renamed by the
sync (`services.erp_partner.remember`). `tax_number` is the NPWP as ERP gave it on the last sync, digits only,
empty when ERP gave none that reads as one (`vendor_matching.clean_tax_number`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `name` | - | - |
| `objects` | - | - |
| `source_id` | - | - |
| `synced_at` | - | - |
| `tax_number` | - | - |

### `class account_payable.models.ErpPartnerPaid`

```python
class ErpPartnerPaid
```

**Bases:** `models.Model`

What ERP shows as paid to one partner in one currency on one day: the sum, and how many payments make it.

Every posted payment ERP types as money out to a supplier counts, whether or not it ever became an AP, as the rules
of `ap_entry_transform.MappedRow.counts_as_vendor_payment` say. Written whole by the sync
(`etl.vendor_paid.record_paid`), which replaces the table each run, so a payment ERP no longer holds is gone from it.

It hangs on the partner, not on the vendor: a vendor is its partners (`VendorSource`), so what a vendor was paid is
the rows of its partners, and merging two vendors (`Vendor.absorb`) moves the partners and with them the rows. The day
is `account_payment.payment_date`, the day treasury received the document and not the day it was paid (see
`APEntry.treasury_received_date`); it is also the day the rupiah figure is priced at, as an AP's is.

DEBT: the day is the received day because the posted day is in ERP's status log, one read per payment for the ~32,000
posted payments (20 Nov 2026: 32,224). Reading the log for all of them removes it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `currency` | - | - |
| `objects` | - | - |
| `paid_on` | - | - |
| `partner` | - | - |
| `payments` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `of_vendor` | The rows of every partner `vendor` holds, with `idr_figure` (the amount in rupiah at the rate of its day) and |

##### `of_vendor`

```python
def of_vendor(vendor)
```

The rows of every partner `vendor` holds, with `idr_figure` (the amount in rupiah at the rate of its day) and
`idr_missing` (the payments of a day whose currency has no rate): the rule of `with_idr`, through `idr_amount`.

### `class account_payable.models.ErpPayment`

```python
class ErpPayment
```

**Bases:** `models.Model`

One ERP payment document (`account_payment`, treasury's O15) behind an AP.

Treasury pays part of a payment by creating a new one for the part paid (a
termin, with its own `number_payment`, posted soon after) while the
original stays a draft and shrinks to the remainder. All stay one payable,
so an AP holds every piece here and its `amount` is their sum. State,
voucher, kind and number describe the piece, not the payable, which is why
they live here.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `also_pays` | - | - |
| `amount` | - | - |
| `badge` | - | `(label, tone)` of this payment's state for the pages; tone '' is neutral. |
| `check_no` | - | - |
| `entry` | - | - |
| `erp_changed_at` | - | - |
| `installment` | - | - |
| `installment_link` | - | - |
| `is_paid` | - | - |
| `joined_via` | - | - |
| `kind` | - | - |
| `misjoined_since` | - | - |
| `number_payment` | - | - |
| `objects` | - | - |
| `partner` | - | - |
| `payment_date` | - | - |
| `payment_id` | - | - |
| `posted_on` | - | - |
| `reissue_of` | - | - |
| `rules_digest` | - | - |
| `state` | - | - |
| `vendor_code` | - | - |
| `voucher_no` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `amount_idr_from` | `amount` in IDR at the AP's own day (`APEntry.amount_idr_from`), so a payment of the whole AP matches its figure. |
| `badge_for` | `badge` of a state value, for totals grouped by state that hold no payment. |
| `clean` | The installment paid is one of this payment's own AP. |
| `link_installment` | Point `installment` at a free installment of this AP with exactly this amount, unless treasury decided by hand. |
| `link_to_installment` | Treasury ties this payment to `installment` of the same AP, whatever the two amounts are. |
| `stands_out_in` | Whether this payment's state is worth a badge on a line of a proposal in `batch_status`. |
| `treasury_kept` | `{ERP id: KEPT_*}` for the `payments` Treasury made something of, which the sync keeps where they are. |
| `unlink_installment` | Treasury lets go of the installment this payment pays; allowed for a dead payment too, which frees its installment. |

##### `amount_idr_from`

```python
def amount_idr_from(rates=None)
```

`amount` in IDR at the AP's own day (`APEntry.amount_idr_from`), so a payment of the whole AP matches its figure.

##### `badge_for`

```python
def badge_for(state)
```

`badge` of a state value, for totals grouped by state that hold no payment.

##### `clean`

```python
def clean()
```

The installment paid is one of this payment's own AP.

`installment.ap_entry` and `entry` are two ways to the AP; a CHECK cannot read the other table, so the rule
lives here for the admin, and every writer in code (`link_installment`, `link_to_installment`, the sync)
only picks installments of `entry`.

##### `link_installment`

```python
def link_installment(pool=None)
```

Point `installment` at a free installment of this AP with exactly this amount, unless treasury decided by hand.

Free: no other live payment realizes it; a reversed one leaves its
installment to the re-issue. Of several, the one the CEO approved
comes first, then one in a batch still open, then the oldest. The
payment's state and the installment's standing do not matter: ERP is
the record, so a posted payment ties to an installment nobody approved
too. A tie the match made stays while the two amounts agree; once the
payment's amount changed it gives way to a free installment of the new
amount, or is cleared when there is none, except a tie to one made from
an ERP payment (`InstallmentSource`), which takes the payment's new
amount instead (`APEntry._follow_payments`), and the tie of a posted
payment, which the money went out under. A tie or a release treasury
made by hand (`installment_link`) is never touched. A legacy tie, made
before the app recorded who tied it, is never cleared and gives way only
when it holds one made from an ERP payment. The caller saves
`installment` and `installment_link`.

`pool` is the `InstallmentPool` of a run that matches many payments; it is told what this one now holds,
so the payment after it sees that. Without one, the pool is read for this payment's AP alone.

##### `link_to_installment`

```python
def link_to_installment(installment)
```

Treasury ties this payment to `installment` of the same AP, whatever the two amounts are.

For what the automatic match leaves out (a bank fee, a rounding, a payment that shrank).
Refused for a dead payment, for a posted one that already pays another installment, for an
installment of another AP, and for one another live payment already realizes. Works on an AP
of any status: it is bookkeeping, not scheduling.

##### `stands_out_in`

```python
def stands_out_in(batch_status)
```

Whether this payment's state is worth a badge on a line of a proposal in `batch_status`.

A line of a proposal is a payable that is still owed, so its payment is a draft until ERP posts it, and every
row of the proposal would carry the same word; the badge is for the payment that is anything else (paid
while the proposal is still being answered, cancelled, reversed, deleted, a status not recognised). A
recorded proposal is the one whose payments are posted: there a draft is the odd one. The one rule for the
approval matrix; the other pages that write a payment's badge keep writing it always.

##### `treasury_kept`

```python
def treasury_kept(payments, installments=None)
```

`{ERP id: KEPT_*}` for the `payments` Treasury made something of, which the sync keeps where they are.

A line of a submitted proposal and a payment recorded as paid sit on the installment made for the payment
(`InstallmentSource`), and the record wins when both are there. A tie made by hand sits on the payment's own row
(`installment_link`, `also_pays`; a legacy tie to an installment of Treasury's own plan is as firm, `link_installment`
never clears it) and deleting the row deletes it, which nothing automatic makes again. `installments` are the
installments of the AP when the caller holds them under a lock, so a record made meanwhile waits.

##### `unlink_installment`

```python
def unlink_installment()
```

Treasury lets go of the installment this payment pays; allowed for a dead payment too, which frees its installment.

Refused for a posted payment: the money went out under that installment, and letting go would make it unpaid again.
The payment stays untied: the automatic match never ties it again, only treasury's own tie does.

### `class account_payable.models.ErpStateTotal`

```python
class ErpStateTotal
```

**Bases:** `NamedTuple`

The ERP payments of an AP in one `state`: how many and how much. `badge` is the `(label, tone)` of `ErpPayment.badge`, so the badge partial draws a total as it draws a payment.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | `Decimal` | - |
| `badge` | `tuple` | - |
| `count` | `int` | - |
| `state` | `str` | - |

### `class account_payable.models.FacilityPayment`

```python
class FacilityPayment
```

**Bases:** `models.Model`

The facility an LC or SKBDN is paid by drawing on: its `PaymentMethod` draws on a facility exactly when it has this.

Kept apart from the method so that cash, which has nothing to say about a facility, leaves no empty column. PROTECT:
deleting a facility would leave the documents drawn on it with no way of paying.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `facility` | - | - |
| `method` | - | - |

### `class account_payable.models.FacilityUsageDocument`

```python
class FacilityUsageDocument
```

**Bases:** `models.Model`

One SKBDN or bank guarantee of a `FacilityUsageList`, as the bank's recap writes it.

A document is not a row of the sheet: it takes several rows there, one for each stage of its UPAS (`UpasStage`),
and is read once per upload, so it is no `InstrumentTerms`, which is one row per AP. `number` stays as the sheet
writes it; documents are matched by `document_key` of it. Only the number and the product must be there: whoever
reads the list sees what the rest leaves empty. `amount` is in the currency of the list's facility. The vendor is
left empty for a guarantee, whose receiver reads as a customer.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `expires_on` | - | - |
| `instrument` | - | - |
| `issued_on` | - | - |
| `note` | - | - |
| `number` | - | - |
| `project` | - | - |
| `term_days` | - | Days from issue to expiry, or None while either is empty. Counted when asked, never stored. |
| `upas_status` | - | - |
| `usage_list` | - | - |
| `vendor` | - | - |

### `class account_payable.models.FacilityUsageList`

```python
class FacilityUsageList
```

**Bases:** `BankSnapshot`

What the bank says its documents (SKBDN, bank guarantees) draw on a facility, as of a day: the recap Treasury
receives from the Biro Fasilitas Bank, kept whole as it was uploaded. Whoever uploads it may not know the facility,
so it can be left out.

Apart from `ObligoList` because the newest list of a facility stands (`standing_on`): one list for both kinds of
line would let today's Obligo paste hide yesterday's SKBDN list of the same facility. Its lines are documents, each
with the stages of its UPAS; whether a document matches an AP is read when the page is drawn and stored nowhere.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `KIND` | - | - |

### `class account_payable.models.Grouped`

```python
class Grouped
```

**Bases:** `NamedTuple`

What `Vendor.group` did: the name of the vendor that stays, the name of the one that went, and how many APs moved.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `gone` | `str` | - |
| `kept` | `str` | - |
| `moved` | `int` | - |

### `class account_payable.models.HeldErpPayment`

```python
class HeldErpPayment
```

**Bases:** `models.Model`

An ERP payment the sync keeps out of the ledger until ERP or Treasury settles why; the attention page lists it.

It has no `ErpPayment` (that row is the reason an AP exists), so nothing else says it is waiting. A row exists
exactly while the payment is held: `APEntryLoader._record_holds` writes it when a run holds the payment back and
removes it when a run reads the payment and files or drops it. The columns are what Treasury needs to find the
payment in ERP; ERP stays the record.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `counted_with` | - | - |
| `currency_symbol` | - | - |
| `document_holders` | - | - |
| `first_seen` | - | - |
| `number_payment` | - | - |
| `objects` | - | - |
| `partner_name` | - | - |
| `payment_date` | - | - |
| `payment_id` | - | - |
| `reason` | - | - |
| `voucher_no` | - | - |
| `waits_for` | - | - |

### `class account_payable.models.HistoryStep`

```python
class HistoryStep
```

**Bases:** `NamedTuple`

One line of a proposal's history (`PaymentBatch.approval_history`): who did something, when, and what.

`kind` is `CREATED`, `FINALIZED`, a `PaymentBatchEvent` kind, or `ANSWERED`: one person's answers in one `stage`
of `LineDecision`, written before or after the submit (`after_submit`), with the `approved` and `rejected` counts
and `at` the last time she wrote one. Only the latest answer per line is stored, so an answer changed later shows once.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ANSWERED` | - | - |
| `CREATED` | - | - |
| `FINALIZED` | - | - |
| `after_submit` | `bool` | - |
| `approved` | `int` | - |
| `at` | `object` | - |
| `by` | `object` | - |
| `kind` | `str` | - |
| `rejected` | `int` | - |
| `stage` | `str` | - |

### `class account_payable.models.ImportedDocument`

```python
class ImportedDocument
```

**Bases:** `models.Model`

The file row an AP was imported from, by the key a re-upload finds it with.

The key is the origin (`IMPORT_CSV` or `IMPORT_INSTRUMENT`), the instrument the row names (the CSV has no such
column) and the document number as `document_key` reads it, so "LC-1" and "lc 1" are one document. The database
holds it unique: two uploads at once, or the Add AP form beside an import, cannot make two APs of one document.
The instrument is the file's, part of the key; the AP's own `instrument` says how it is settled. An AP without a
row here was not imported: ERP made it, or someone typed it in the admin.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `document_key` | - | - |
| `entry` | - | - |
| `instrument` | - | - |
| `origin` | - | - |

### `class account_payable.models.Installment`

```python
class Installment
```

**Bases:** `models.Model`

One termin of an `APEntry`: part of its amount, due on a date when it has one.

`amount` is in the AP's own currency (`APEntry.currency`), the same unit
as `APEntry.amount`. The cap on the sum lives in
`APEntry.schedule_installments`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `amount_idr` | - | - |
| `ap_entry` | - | - |
| `created_at` | - | - |
| `due_date` | - | - |
| `erp_state` | - | 'paid', 'taken_back' or '' (see `InstallmentQuerySet.taken_back`): the annotation of `with_erp_state` when the row came with it. |
| `is_paid` | - | An ERP payment realizing it is posted, or treasury recorded it paid outside ERP. |
| `label` | - | - |
| `objects` | - | - |
| `paying_payments` | - | The ERP payments tied to this installment, in `payment_id` order: the one tied to it and those that also pay it. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `amount_idr_from` | `amount` in IDR at the rate in force on `due_date`, else on the AP's own day; None without a rate. |
| `labels` | Installments `ids` as treasury reads them, for an error message. |
| `record_manual_payment` | `by`, who proposes payments (Treasury), records this installment paid outside ERP. |

##### `amount_idr_from`

```python
def amount_idr_from(rates=None)
```

`amount` in IDR at the rate in force on `due_date`, else on the AP's own day; None without a rate.

The AP's own day is the one `APEntry.amount_idr_from` converts at, so a
whole termin without a due date matches the AP's IDR figure. The rate
is ours (`currency.CurrencyConverter`), not the one ERP booked on the
payment document.

##### `labels`

```python
def labels(ids)
```

Installments `ids` as treasury reads them, for an error message.

##### `record_manual_payment`

```python
def record_manual_payment(by, paid_on, note='')
```

`by`, who proposes payments (Treasury), records this installment paid outside ERP.

Only for an AP with no ERP payment (ERP says paid for the others), only
once the CEO approved the installment in a finalized batch, and once.
The installment row lock keeps two clicks from recording it twice.

### `class account_payable.models.InstallmentPool`

```python
class InstallmentPool(entry_ids=())
```

What `ErpPayment.link_installment` chooses among, read once for some APs and kept in step with the matches made.

A run matches payments one after the other and each sees what the ones before it took or gave up. Read from the
database that is a flush, a read of the payment and a read of the free installments per payment; held here it is
a few statements per set of APs. The rule is the one `_free_installments` writes in SQL: an installment is free for
a payment when no live ERP payment but that one realizes it (by `installment` or `also_pays`), and the free ones
come in the order the match picks them. Payments are named by their ERP id, which a payment not stored yet has too.

The caller says what it changed: `sync` for a payment it matched or filed, `follow` for one whose state moved.
It says what it stored too (`written`), and shows each tie it is about to store against the database
(`reconcile`), so a tie someone else made meanwhile stays.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `assume_empty` | APs made since: they have no installment and no payment to read. |
| `cover` | Read the installments of these APs and every ERP payment that belongs to one of them or realizes one of them. |
| `ensure` | Cover `entry_id` if it was not asked for, so a payment of an AP nobody named still gets the right answer. |
| `external` | A live payment other than the run's holds `installment_id` in the database: the match must not give it away. |
| `first_free` | The first installment of the AP of `payment`, in picking order, of its amount that no other live payment realizes. |
| `follow` | Record whether `payment` is live now, for one whose state moved. |
| `installment` | The `Installment` with this pk, with `mirrored`; read alone when a tie reaches outside the APs covered. |
| `reconcile` | Whether the tie `stored` now in the database is not the one the run last read or wrote for `payment`. |
| `restore` | `payment` goes back to the tie `stored` in the database, which is what stays for it: the run does not write its own. |
| `stored` | Put into `payment` the tie stored for it: it was read some time ago, and treasury may have tied or let go since. |
| `sync` | Record the tie `payment` holds now and whether it is live, for a payment matched or filed here. |
| `unavailable` | Whether the installment `payment` was matched to cannot be written for it: deleted, or someone else's now. |
| `vanish` | `installment_id` was deleted since it was read: it is offered to nobody. |
| `written` | The tie of `payment` is stored now, as the run holds it. |

##### `assume_empty`

```python
def assume_empty(entry_ids)
```

APs made since: they have no installment and no payment to read.

##### `cover`

```python
def cover(entry_ids)
```

Read the installments of these APs and every ERP payment that belongs to one of them or realizes one of them.

##### `ensure`

```python
def ensure(entry_id)
```

Cover `entry_id` if it was not asked for, so a payment of an AP nobody named still gets the right answer.

##### `external`

```python
def external(installment_id, payment_id, also)
```

A live payment other than the run's holds `installment_id` in the database: the match must not give it away.

##### `first_free`

```python
def first_free(payment)
```

The first installment of the AP of `payment`, in picking order, of its amount that no other live payment realizes.

##### `follow`

```python
def follow(payment)
```

Record whether `payment` is live now, for one whose state moved.

##### `installment`

```python
def installment(pk)
```

The `Installment` with this pk, with `mirrored`; read alone when a tie reaches outside the APs covered.

##### `reconcile`

```python
def reconcile(payment, stored)
```

Whether the tie `stored` now in the database is not the one the run last read or wrote for `payment`.

Someone else tied it or let go of it meanwhile (treasury, by hand). That tie stays: `payment` takes it, the
pool records it (what the run took from it is free again, what treasury took is held), and the caller leaves
the tie it matched unwritten.

##### `restore`

```python
def restore(payment, stored)
```

`payment` goes back to the tie `stored` in the database, which is what stays for it: the run does not write its own.

##### `stored`

```python
def stored(payment)
```

Put into `payment` the tie stored for it: it was read some time ago, and treasury may have tied or let go since.

##### `sync`

```python
def sync(payment)
```

Record the tie `payment` holds now and whether it is live, for a payment matched or filed here.

##### `unavailable`

```python
def unavailable(payment)
```

Whether the installment `payment` was matched to cannot be written for it: deleted, or someone else's now.

##### `vanish`

```python
def vanish(installment_id)
```

`installment_id` was deleted since it was read: it is offered to nobody.

##### `written`

```python
def written(payment)
```

The tie of `payment` is stored now, as the run holds it.

### `class account_payable.models.InstallmentQuerySet`

```python
class InstallmentQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `approved` | Installments whose approval by the finalizer (CEO) counts: approved on record and not on hold. |
| `approved_on_record` | Installments the finalizer (CEO) approved in a finalized batch, whether or not ERP took the payment back since. |
| `editable` | Never in a batch and with no payment out, posted in ERP or recorded by treasury: what may still change or go. |
| `free` | May go into a new batch: not paid (`unpaid`), not in a batch still open, not approved by the finalizer. |
| `held_by` | `{pk: batch pk}` of the proposal holding each row here: an open one, a recorded one, or the one the CEO approved it in. |
| `in_draft_proposal` | The rows on a line of a draft-phase proposal. `of` is accepted for the callers written when a draft was its creator's, and not read. |
| `locked` | In a batch still open, or approved by the finalizer (`approved`, so not on hold): spoken for, paid or not yet. |
| `paid` | Paid: `Installment.is_paid` is true. Whatever is not `unpaid`, so the two cannot disagree (a test holds them). |
| `pending` | Not approved yet, of an AP still open in ERP: money still to go out. |
| `recorded` | On a line of a recorded batch: the payment was already out when the list was made. |
| `refused_by_open_batch` | `{pk: code}` of the rows here that cannot go into a new open batch: 'ap_not_open', 'paid' or 'in_another_batch'. |
| `refused_by_record` | `{pk: code}` of the rows here that cannot go into a recorded batch: 'not_paid' or 'in_another_batch'. |
| `rejected_batches` | `{installment pk: batch pk}`: the latest finalized batch whose finalizer (CEO) rejected each one here. |
| `taken_back` | ERP took the payment back: not paid, no live ERP payment realizes it, and ERP dropped one or more of its payments. |
| `unpaid` | Not paid: `Installment.is_paid` is false, whatever batch it sits in. |
| `with_erp_state` | Annotate `erp_state`, for every row in one query: 'paid', 'taken_back' or '' (see `paid`, `taken_back`). |
| `with_held` | Annotate `held`: the installment sits on a line of a draft-phase proposal (`in_draft_proposal`). |
| `with_paid_amount` | Annotate `paid_amount`: what the posted ERP payments tied to the installment add up to; None with no such payment. |
| `with_standing` | Annotate `standing`, for every row in one query: 'paid', 'approved', 'in_batch', 'linked' or 'free'. |

##### `approved`

```python
def approved()
```

Installments whose approval by the finalizer (CEO) counts: approved on record and not on hold.

An approval is on hold while ERP has taken the payment back and no live payment realizes the installment again
(`taken_back`). Derived on every read and never stored, so a payment tied again makes the approval count with no
action by anyone. Every reader of "approved" goes through here, `held_by` and `finalize`'s clash check included.

##### `approved_on_record`

```python
def approved_on_record()
```

Installments the finalizer (CEO) approved in a finalized batch, whether or not ERP took the payment back since.

The decision as the batch recorded it. What counts today is `approved`; this is for a reader that asks what the
CEO decided, or that must still find an approval ERP has put on hold.

##### `editable`

```python
def editable(draft_of=None)
```

Never in a batch and with no payment out, posted in ERP or recorded by treasury: what may still change or go.

Stricter than `free`: an installment a finalized batch once listed is
history, and one a posted payment realizes no longer stands for a plan. A
payment that is only a draft, or died, is no money out, so the installment it
is tied to may change or go: the payment comes loose (`ErpPayment.installment`
is SET_NULL) and `APEntry.link_payments` ties it again to a termin of its amount.

With `draft_of`, the person editing: when they may propose payments (Treasury), a line of a draft-phase proposal
(`PaymentBatchQuerySet.drafts`) does not hold the installment: its amount and due date may change under the
line, which only goes when treasury takes it out of the proposal (`set_installments`). Any Treasury person may
edit any draft, but a proposal under review is locked, so its lines still hold, and so do they for anyone who
cannot propose.

##### `free`

```python
def free()
```

May go into a new batch: not paid (`unpaid`), not in a batch still open, not approved by the finalizer.

##### `held_by`

```python
def held_by()
```

`{pk: batch pk}` of the proposal holding each row here: an open one, a recorded one, or the one the CEO approved it in.

##### `in_draft_proposal`

```python
def in_draft_proposal(of=None)
```

The rows on a line of a draft-phase proposal. `of` is accepted for the callers written when a draft was its creator's, and not read.

##### `locked`

```python
def locked()
```

In a batch still open, or approved by the finalizer (`approved`, so not on hold): spoken for, paid or not yet.

##### `paid`

```python
def paid()
```

Paid: `Installment.is_paid` is true. Whatever is not `unpaid`, so the two cannot disagree (a test holds them).

Written as what makes a row paid, not as the exclusion of `unpaid`, whose NOT INs would nest inside the
correlated EXISTS of `with_erp_state` and `taken_back`. A payment pays the installment it is tied to and the
ones it also pays (`ErpPayment.also_pays`).

##### `pending`

```python
def pending()
```

Not approved yet, of an AP still open in ERP: money still to go out.

##### `recorded`

```python
def recorded()
```

On a line of a recorded batch: the payment was already out when the list was made.

##### `refused_by_open_batch`

```python
def refused_by_open_batch()
```

`{pk: code}` of the rows here that cannot go into a new open batch: 'ap_not_open', 'paid' or 'in_another_batch'.

The rules of `PaymentBatch.add_installments`, written once and answerable per row. 'paid' also covers a
row paid by treasury outside ERP; 'in_another_batch' is `locked`.

##### `refused_by_record`

```python
def refused_by_record()
```

`{pk: code}` of the rows here that cannot go into a recorded batch: 'not_paid' or 'in_another_batch'.

The rules of `PaymentBatch.record`. 'in_another_batch' is `locked` or `recorded`: the CEO's approvals and the
open proposals are not Treasury's to overwrite, and a payment run is recorded once.

##### `rejected_batches`

```python
def rejected_batches()
```

`{installment pk: batch pk}`: the latest finalized batch whose finalizer (CEO) rejected each one here.

Kept whatever happened next: one approved in a later batch is both, and
`approved_on_record` says which decision stands.

##### `taken_back`

```python
def taken_back()
```

ERP took the payment back: not paid, no live ERP payment realizes it, and ERP dropped one or more of its payments.

Dropped means a dead payment (`DEAD_STATES`) is tied to it or also pays it, or its AP is cancelled
(`APEntryQuerySet.cancelled`), which also covers a payment that died before any was tied. A live payment
beside the dead one (a re-issue still in draft) realizes it again, so it is not taken back.

##### `unpaid`

```python
def unpaid()
```

Not paid: `Installment.is_paid` is false, whatever batch it sits in.

Paid is recorded by treasury, or realized by an ERP payment in the paid
state. A draft ERP payment can be linked before the CEO has seen the
installment, so it does not count as paid.

##### `with_erp_state`

```python
def with_erp_state()
```

Annotate `erp_state`, for every row in one query: 'paid', 'taken_back' or '' (see `paid`, `taken_back`).

`Installment.erp_state` returns the annotation when the row came with it.

##### `with_held`

```python
def with_held(of=None)
```

Annotate `held`: the installment sits on a line of a draft-phase proposal (`in_draft_proposal`).

##### `with_paid_amount`

```python
def with_paid_amount()
```

Annotate `paid_amount`: what the posted ERP payments tied to the installment add up to; None with no such payment.

It differs from `amount` when treasury tied a payment of another amount by hand (`ErpPayment.link_to_installment`).
What such a payment also pays (`ErpPayment.also_pays`) is another installment's, so it is taken out here.

##### `with_standing`

```python
def with_standing()
```

Annotate `standing`, for every row in one query: 'paid', 'approved', 'in_batch', 'linked' or 'free'.

The first that holds wins: paid (not `unpaid`), approved by the finalizer, in a batch still open
(the rest of `locked`), linked to an ERP payment that is not paid yet, else free. "In a batch"
is `locked`, so an installment on a line the finalizer rejected is free again, as `free` says.

### `class account_payable.models.InstallmentSource`

```python
class InstallmentSource
```

**Bases:** `ERPSourceBase`

The ERP payment (`account_payment`) an `Installment` was made from by `APEntry.derive_installments`.

OneToOne, like the other markers: an installment is made for at most one payment, and one payment
has at most one installment made for it. What it guards is that the installment came from ERP at
all: one without a marker is a plan treasury wrote here, and the sync never changes or removes it.
One with it follows its payment's amount and goes when the payment dies before a batch took it
(`etl.ap_entry_load.APEntryLoader`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `installment` | - | - |

### `class account_payable.models.InstrumentStatus`

```python
class InstrumentStatus
```

**Bases:** `models.Model`

The status Treasury gives an LC or SKBDN, as it writes it (`C`, `E`, ...), and the Status UPAS and Status Dokumen
the bank's recap writes (`FacilityUsageDocument.upas_status`, `UpasStage.document_status`).

The list is Treasury's and still growing, so a lookup table rather than choices. Rows are created on first use
(`named`), never by migration.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `named` | - |

##### `named`

```python
def named(name)
```

### `class account_payable.models.InstrumentTerms`

```python
class InstrumentTerms
```

**Bases:** `models.Model`

What the bank holds against an LC or SKBDN it has opened: the cash blocked as collateral, the day it expires and
its status, as Treasury types them.

One row per AP, and the row is what says the bank opened the document (`APEntryQuerySet.opened`): an LC or SKBDN
without one is still outstanding. The three may all be empty. They sit beside the AP because a payable settled by
TT has none of them. `collateral` is in the AP's currency (the unit of `APEntry.amount`): cash of the company that
the bank blocks, not a loan, so nothing here subtracts it from a limit or a balance. Which facility pays the
document is `PaymentMethod`, chosen before the bank opens it.

DEBT: nothing writes this row from ERP yet, though the opening and the blocking are payments there. A marker table
in the pattern of `InstallmentSource`, filled by the sync from those payments, removes it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ap_entry` | - | - |
| `collateral` | - | - |
| `expiry_date` | - | - |
| `status` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `audit_facts` | What the log keeps of the terms of `entry`, as `{field: text}`: `opened` is 'yes' once the row exists, and a |

##### `audit_facts`

```python
def audit_facts(entry)
```

What the log keeps of the terms of `entry`, as `{field: text}`: `opened` is 'yes' once the row exists, and a
term not given is empty text.

### `class account_payable.models.LineDecision`

```python
class LineDecision
```

**Bases:** `models.Model`

One person's approve/reject on one batch line in one stage: a cell of the matrix.

The review stage is the cells of the people with a column in the Treasury review (`PaymentBatch.review_stage_ids`),
who go on changing them until the finalize; the approval stage is what the other members of the matrix answer once the
proposal is submitted, the finalizer's decision included. Hers is written only by her answer, or by `finalize` for the
lines she took the starting answers on. A person who holds both has a row in each, so who may review and who may
finalize stays a matter of Access Control and the two never read as one answer. The stage says whose column the
cell is in, not when it was written.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `APPROVAL` | - | - |
| `REVIEW` | - | - |
| `STAGE_CHOICES` | - | - |
| `approved` | - | - |
| `audit_prefetch` | - | - |
| `carried` | - | Is this a suggestion from her own earlier answer, not from what the others answered? |
| `decided_at` | - | - |
| `decided_by` | - | - |
| `line` | - | - |
| `objects` | - | - |
| `remark` | - | - |
| `stage` | - | - |
| `suggested` | - | - |
| `verdict` | - | 'approved' or 'rejected': the word the matrix and its PDF give the answer. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `suggestion` | An answer `user_id` may press to make it hers: not saved, drawn only to her, never read as an answer. |

##### `suggestion`

```python
def suggestion(line_id, user_id, stage, approved, remark='', source=AGREED)
```

An answer `user_id` may press to make it hers: not saved, drawn only to her, never read as an answer.

### `class account_payable.models.LineDecisionQuerySet`

```python
class LineDecisionQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `answer` | Write `by`'s answer on `line` in `stage`, with the remark she gave it; returns the `LineDecision`. |
| `in_matrix` | The cells the matrix draws: at most one per line and person. |
| `of_finalizers` | The decision of a finalized batch: the approval cells of whoever finalized it. |
| `without_hidden` | Leave out the approval cells of the columns a reader may not read yet: the one rule for every reader of cells. |

##### `answer`

```python
def answer(line, by, stage, approved, remark=None)
```

Write `by`'s answer on `line` in `stage`, with the remark she gave it; returns the `LineDecision`.

No remark (None) keeps the one she gave this same answer before, so pressing a tick again does not wipe what
she wrote under it; answering the other way, or giving an empty remark, leaves none. The caller holds the lock
of the proposal, which is what keeps the read and the write one step.

##### `in_matrix`

```python
def in_matrix()
```

The cells the matrix draws: at most one per line and person.

A person who answered in the Treasury review and also holds the final approval (`ReviewParticipant.approves_too`)
has two rows on a line, her review answer and her approval. The matrix draws the approval, so her review row is
left out; everyone else's rows are drawn whatever their stage.

##### `of_finalizers`

```python
def of_finalizers()
```

The decision of a finalized batch: the approval cells of whoever finalized it.

One rule for every reader that asks what the finalizer decided, so none of them can read a review answer
(`LineDecision.REVIEW`) as that decision.

##### `without_hidden`

```python
def without_hidden(hidden)
```

Leave out the approval cells of the columns a reader may not read yet: the one rule for every reader of cells.

`hidden` is `{batch id: user ids}`, each from `PaymentBatch.hidden_column_ids`. Review answers stay: the people with
a column in the Treasury review read each other's before the submit.

### `class account_payable.models.ManualPayment`

```python
class ManualPayment
```

**Bases:** `models.Model`

One installment paid outside ERP, as treasury recorded it.

An LC or SKBDN is paid in ERP only when the bank debits its document, so
until that debit arrives nothing else tells the cockpit the money went
out; this is the counterpart of an `ErpPayment` in a paid state. Made by
`Installment.record_manual_payment`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `installment` | - | - |
| `note` | - | - |
| `paid_on` | - | - |
| `recorded_by` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `undo` | `by`, who proposes payments (Treasury), takes back a payment recorded by mistake. |

##### `undo`

```python
def undo(by)
```

`by`, who proposes payments (Treasury), takes back a payment recorded by mistake.

### `class account_payable.models.ObligoLine`

```python
class ObligoLine
```

**Bases:** `models.Model`

One row of an Obligo list: the BTD, and the vendor and the day it falls due when whoever pasted it knows them.

Whoever knows which BTDs are on the list is not always who knows the vendor or the due date, so the BTD is the only
cell a line must have and `gaps` says which of the others is still empty. The same BTD twice in one list is
allowed: finding that is what the list is read for. Rows keep the order they were pasted in (`pk`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `GAP_CELLS` | - | - |
| `GAP_EXCUSED_BY` | - | - |
| `amount` | - | - |
| `btd` | - | - |
| `disbursed_days` | - | Days from the disbursement to today, or None while the line has none. Counted when asked, never stored. |
| `disbursed_on` | - | - |
| `due_date` | - | - |
| `gaps` | - | The `GAP_CELLS` the line leaves empty, in their order. Read off the line itself and stored nowhere, so |
| `obligo_list` | - | - |
| `vendor` | - | - |

### `class account_payable.models.ObligoList`

```python
class ObligoList
```

**Bases:** `BankSnapshot`

What the bank says the company owes it under one facility, as of a day: the list Treasury pastes from the bank.
Whoever pastes it may not know the facility, so it can be left out.

The lines are free text of the sheet, held as a BTD and, when the sheet gives them, a vendor, a due date and the day
the bank disbursed; whether a line is right or leaves one of those empty is read when the page is drawn
(`services.obligo_check`) and stored nowhere.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `KIND` | - | - |

### `class account_payable.models.PaymentBatch`

```python
class PaymentBatch
```

**Bases:** `models.Model`

Installments treasury proposes together, decided per line in a matrix; or recorded once they were paid.

Rows are installment lines, columns are people (`column_users`). The
column of whoever finalizes is the final decision and `finalize` freezes
it. `status` is derived from the timestamps, and for an unsubmitted batch from its
`PaymentBatchEvent` log, so it cannot disagree with them.

A draft is Treasury's shared work: any person who proposes payments edits it. The head of Treasury (`SUBMIT`)
takes it into review (`start_review`), which locks it and shows the matrix with the columns of everyone who
holds `REVIEW` (`review_columns`): each decides the lines in her own column (`review_line`), they see one
another's, and the head of Treasury submits (`submit`). The final column then starts from what the approvers
answered alike (`starting_answers`); the review columns are kept (`ReviewParticipant`) and their holders go on
answering in them until the finalize.

A recorded batch (`record`) is the list of what one payment run paid, made after the payments were posted
in ERP. Nobody decided anything in it: it has lines and no decisions, and no finalizer.

Who may do what is a capability of the person (`account_payable.rbac`),
asked of the user each method receives; the batch keeps no list of seats.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ANY_STATUS` | - | - |
| `LIFECYCLE` | - | - |
| `MATRIX_STAGES` | - | - |
| `NOTE_LENGTH` | - | - |
| `STATUS_LABELS` | - | - |
| `UNFINALIZED` | - | - |
| `UNSUBMITTED_STAGES` | - | - |
| `audit_prefetch` | - | - |
| `balance_day` | - | The day this proposal is priced at: today for a draft, the day it was submitted. The day of the balances it |
| `created_at` | - | - |
| `created_by` | - | - |
| `default_title` | - | The name a proposal has before anyone titles it: the week it was submitted in, and which of that week's it was from the second on. |
| `finalized_at` | - | - |
| `finalized_by` | - | - |
| `has_matrix` | - | Whether this proposal's page draws the approval matrix (`MATRIX_STAGES`); the one rule the page, the |
| `is_in_review` | - | Submitted and not finalized (`status` 'in_review'), read off the two columns: unlike `status`, never the events of a draft. |
| `is_recorded` | - | - |
| `label` | - | `title (#pk)`: how a proposal is named where two of them can share a title (`_shared_with`, the allocation calendar). |
| `label_suffix` | - | The part of `label` after the title: the number, which no retitling changes. |
| `lifecycle` | - | `LIFECYCLE` as (status, 'done' \| 'now' \| 'next') pairs for the path drawn in the page header; empty when recorded. |
| `note` | - | - |
| `objects` | - | - |
| `opening_balance` | - | IDR cash on hand the decision is made against, or None: no balance written for the day, or one without a rate. |
| `opening_balance_day` | - | The day of the balances this proposal reads, the latest day any of its rows was written; None without rows. |
| `opening_balance_lines` | - | `[(finance.OpeningBalance row, its IDR)]`, IDR first; empty when none was chosen or taken. |
| `opening_balance_note` | - | 'missing' when the proposal rests on no balance, else ''. A reader is told only that nothing was chosen or taken. |
| `opening_balance_priced` | - | `opening_balance_lines` with the rate each foreign amount was priced at, and who else rests on the row, as |
| `posted_range` | - | `(first, last)`: the earliest and the latest day a payment of this batch turned posted in ERP, per its status log. |
| `proposed_total_idr` | - | IDR total of every line; None if one line's currency has no rate. |
| `reviewed_by_id` | - | The id of whoever started the review this batch went through, from the draft's lock on: also once it is submitted. |
| `reviewer` | - | The user who started the review the batch is under now, or None unless its `status` is 'reviewing'. |
| `status` | - | 'draft' \| 'reviewing' \| 'in_review' \| 'finalized' \| 'recorded'. |
| `submitted_at` | - | - |
| `title` | - | What people call the proposal: its title (`note`), or `default_title` when there is none. |
| `week_ordinal` | - | 1 for the first batch submitted in its week, 2 for the next, and so on; None for a draft and a recorded batch. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `add_installments` | Add lines for `installments`, put there by `by`; returns the number of lines created. |
| `answer_plan` | The `AnswerPlan` of `by` answering the lines with these ids (`among`, this proposal's) as `approved`. |
| `apply_erp_changes` | Clean the draft of the lines ERP has moved past; `by` must be able to propose payments (Treasury). |
| `approval_history` | What happened to the proposal, oldest first, as `HistoryStep`s: made, the review's start, return and submit, each |
| `approved_total_idr_for` | IDR total of the lines `user` approved; None if one has no rate. |
| `balance_for` | Opening balance left if `user`'s column were followed; `lines` and `decisions` as for `approved_total_idr_for`. |
| `carried_answers` | `{line pk: LineDecision}`: what `by` approved on the same termin in the last proposal the finalizer rejected it in. |
| `cash_total_idr_for` | IDR total of the lines `user` approved that are paid out of cash; None if one has no rate. |
| `choose_opening_balance` | Rest this proposal on the balances that stand on `day`, in place of what it rested on or would take unasked. |
| `clean_title` | `text` trimmed and cut at `NOTE_LENGTH`: the one rule for a title a person wrote and for one made from the default name. |
| `column_refusal` | `(code, message)` of why `by` may not write her own column in the phase the proposal is in, else None. |
| `column_users` | `[(user, tier or None), ...]` for the matrix columns, `tier` being `rbac.tier(user)`. |
| `copy_decisions` | Make `to_user`'s column a copy of `from_user`'s: a line `from_user` left open is cleared too. |
| `currency_positions_for` | `[CurrencyPosition]` of `user`'s column, one per currency, rupiah first; empty when all of it is rupiah. |
| `decide` | `by`, who sits in the matrix, approves or rejects one line; the remark is optional. |
| `decide_all` | `by` approves, or rejects, the lines with these ids (`among`) in their own column; returns the `AnswerPlan` done. |
| `deciders_done` | Has every column that decides before the final one answered every line? Only then does the final one have starting answers. |
| `deciders_progress` | The `DecidersProgress` of the columns that decide before the final one. |
| `decisions_by_cell` | `{(line id, user id): LineDecision}`: the cells of this batch's matrix that hold a decision, in one query. |
| `discard` | Throw the proposal away with its lines; the installments stay, free to reuse. |
| `discard_refusal_for` | Why `by` cannot discard this proposal as a `DiscardRefusal`; None when they can. The one rule of the discard. |
| `download_filename` | The name of a file made from this proposal: its title as people see it, then `extension` ('xlsx', 'pdf'). |
| `drop_opening_balance` | Take `row` off what this proposal rests on, at any stage: whoever deletes that allocation decides, not this proposal. |
| `final_column_waits` | Is the proposal in review with a column ahead of the final one still to answer? |
| `finalize` | `by`, who may finalize (the CEO), closes the batch; their column becomes the decision. |
| `get_additional_data` | What `auditlog` keeps on each row of this proposal: the stage it was at, which is no column. A delete row reads |
| `has_review_column` | Does `user` have a column in the review of this proposal now? The answer `review_columns` gives, for one person. |
| `hidden_column_ids` | Ids of the people whose column `viewer` may not read yet: whoever finalizes, until the columns ahead of hers have answered. |
| `hidden_columns` | `{batch id: ids}` of the columns `viewer` may not read yet in `batches`: the form `without_hidden` and `disputed` take. |
| `idr_by_installment` | `{installment id: IDR amount or None}` for every line, converted once. |
| `is_trial` | A trial run: a demo persona made it, so its matrix is the demo people's (`here` is `seating.read()`). |
| `lines_no_longer_paid` | The lines of a recorded batch whose installment is not paid any more; none for any other batch. |
| `matrix_refusal_text` | Why this batch has no approval matrix to download, as a sentence; None when it has one. |
| `may_change_lines` | Whether `by` may change the lines of a draft: the Edit level of `PROPOSALS`. Whether this is a draft is `_lock`'s. |
| `may_choose_balance` | Whether `by` may choose the allocation this proposal rests on now: not once it is final, and with `PROPOSALS` Change. |
| `may_set_note` | Whether `by` may change the title of this proposal: at any stage, with `PROPOSALS` Change. |
| `may_unlink_balance` | Whether `by` may take the allocation off this proposal: they may choose it, and a choice or a submit pinned one. |
| `newer_opening_balances` | The rows written after the ones this proposal rests on that change what stands on its day, until it is finalized. |
| `open_review_columns` | `[(user, lines left)]`: the review columns, the reviewer's own apart, that have lines without an answer. |
| `price_lines` | Fill `idr_by_installment` at `rates` from the lines already loaded, with `installment__ap_entry`: no query. |
| `prime_opening_balances` | Read what the drafts among `batches` take for today once, so a list costs a few queries and not a few per |
| `prime_week_ordinals` | Work out `week_ordinal` of every submitted batch in `batches` with no query. |
| `record` | A recorded batch of `installments`, made by `by`, who proposes payments (Treasury); returns it. |
| `refresh_from_db` | - |
| `remove_line` | Take one line out of the draft. The installment stays, free to reuse. |
| `remove_lines` | Take lines out of the proposal under one lock, while it is at one of `stages`. The installments stay, free to reuse. |
| `return_to_draft` | Unlock a proposal under review, so Treasury may change its lines again. Any `SUBMIT` holder may, a stand-in included. |
| `review_columns` | The people with a column in the Treasury review, in matrix order: the holders of `REVIEW`, the reviewer among them if she holds it. |
| `review_line` | `by` approves or rejects one line of the proposal under review, in her own column; the remark is optional. |
| `review_participant_ids` | Ids of the people who had a column in the review, which the matrix still draws after the submit. |
| `review_progress` | `(decided, total)`: the lines `by` has decided, of all the lines here. `by` defaults to the reviewer; with none, nothing is decided. |
| `review_stage_ids` | Ids of the people whose cells in the matrix are their review answers: the participants who do not also hold the final approval. |
| `seated` | The `people` who belong to this batch's matrix: the demo people in a trial run, everyone else in a real one. |
| `set_line_remark` | Replace the remark on `line` ('' for none), trimmed; refused above `PaymentBatchLine.REMARK_LENGTH`. |
| `set_note` | Replace the title of this proposal, trimmed and cut at `NOTE_LENGTH`; '' goes back to `default_title` (`title`). |
| `stale_lines` | The lines ERP has moved past, each carrying `erp_state`: 'paid' or 'taken_back'. None for a recorded batch. |
| `stale_token` | A digest of the lines ERP moved past, `stale` being their `(line pk, erp_state)` pairs. |
| `start_review` | The head of Treasury (`SUBMIT`) takes the draft into review: it is locked for Treasury and `by` is its reviewer. |
| `starting_answers` | `{line pk: (approved, remark)}`: what the columns before the final one answered alike, once they all answered. |
| `starting_digest` | A digest of `starting_answers`, remarks included: what the finalize dialog carries, so a click writes what the person read. |
| `submit` | The reviewer sends the proposal under review to the matrix. |
| `unanswered` | `[(user, lines left)]`: each column of a proposal in the matrix, the final one included, that has lines still to answer. |
| `unlink_opening_balance` | Take every pinned balance off this proposal, the way back from `choose_opening_balance`. |
| `vendor_total_idr` | `(IDR total, line count)` of the lines of this proposal whose AP is `vendor_id`'s; the total is None if one has no rate. |
| `with_starting_answers` | `cells` (`decisions_by_cell`) and, for `viewer`, who finalizes, what the columns before hers agreed on. |

##### `add_installments`

```python
def add_installments(installments, by=None)
```

Add lines for `installments`, put there by `by`; returns the number of lines created.

Only a draft takes lines: one under review is locked. Any Treasury person may add to any draft; `by` is
recorded on each new line (`PaymentBatchLine.added_by`) and is None when nobody in particular does it.
Already in this batch: skipped. Not free (see `InstallmentQuerySet.free`:
in another batch still open, approved by the CEO in a finalized batch,
or paid) or its AP not open (paid, cancelled, or in an unrecognised
ERP status): the whole call fails.

##### `answer_plan`

```python
def answer_plan(by, approved, among, remark='', *, moved=None, held=None)
```

The `AnswerPlan` of `by` answering the lines with these ids (`among`, this proposal's) as `approved`.

Reading only: the page shows it before the click (no remark typed yet), and `decide_all` computes it again
under the lock with the remark. A line ERP paid or cancelled (`stale_lines`) is skipped when approving, as
`decide` refuses it, and answered when rejecting, as `decide` allows. A non-empty `remark` is written on every
line answered, one already answered this way with another remark included; an empty one leaves a held remark alone:
the box that sends it starts empty, where a line's own box holds the remark and clears it when emptied
(`LineDecisionQuerySet.answer`).

`moved` (the ids `stale_lines` gives) and `held` (`{line id: (approved, remark)}` of `by`'s own column) are
what a caller that already read them passes in, so the page asks for its two plans with no query. Without
them the plan reads both, as `decide_all` must under its lock.

##### `apply_erp_changes`

```python
def apply_erp_changes(by, expected=None)
```

Clean the draft of the lines ERP has moved past; `by` must be able to propose payments (Treasury).

A line whose installment is paid leaves the draft and goes, with the other paid ones, into one recorded batch
(`record`, which judges them again once the lines are gone). A line whose payment ERP took back just leaves,
its installment free again. All or none: when `record` refuses, every line stays. Nothing stale is not an error.
`expected` is the `stale_token` of the lines the person saw: another list under the lock (a sync landed since
the page was drawn) is refused and nothing is done, so a line nobody read is never recorded or removed.

##### `approval_history`

```python
def approval_history(viewer)
```

What happened to the proposal, oldest first, as `HistoryStep`s: made, the review's start, return and submit, each
person's answers per stage, and the finalize. Read from what is stored, nothing more: an answer a person changed,
or one that was dropped, leaves no trace here (`LineDecision` keeps the latest). The answers of a person in one
stage show in two steps when some were written before the submit and some after (`HistoryStep.after_submit`). A
recorded proposal has no decisions, so its history is the one step of being made. The answers of a column
`hidden_column_ids(viewer)` names are left out.

##### `approved_total_idr_for`

```python
def approved_total_idr_for(user, lines=None, decisions=None)
```

IDR total of the lines `user` approved; None if one has no rate.

`lines` (this batch's) and `decisions` (`decisions_by_cell`) are rows the caller already holds: the matrix
totals every column from them with no query per person. Without them, one query.

##### `balance_for`

```python
def balance_for(user, lines=None, decisions=None)
```

Opening balance left if `user`'s column were followed; `lines` and `decisions` as for `approved_total_idr_for`.

Only the approved lines paid out of cash are taken from it (`_cash_ids`). None without an opening balance, or
when such a line's currency has no rate: a partial sum would be a wrong balance, not a smaller one.

##### `carried_answers`

```python
def carried_answers(by)
```

`{line pk: LineDecision}`: what `by` approved on the same termin in the last proposal the finalizer rejected it in.

A suggestion for her own column, in the stage she may write now (`column_refusal`), like the final column's
starting answers: not saved, so `deciders_done`, the totals and the PDF never read it as an answer, and `decide`
writes it when she presses it. A termin the finalizer has approved in any proposal (`approved_on_record`) gets
none, since a later approval, taken back by ERP, outweighs the rejection before it. A line ERP has moved past
(`stale_lines`) gets none, and neither does the final column, which starts from `starting_answers`.

##### `cash_total_idr_for`

```python
def cash_total_idr_for(user, lines=None, decisions=None)
```

IDR total of the lines `user` approved that are paid out of cash; None if one has no rate.

##### `choose_opening_balance`

```python
def choose_opening_balance(by, day)
```

Rest this proposal on the balances that stand on `day`, in place of what it rested on or would take unasked.

Treasury's, from the draft until the proposal is finalized. `day` must be a day something was written for: a
day with nothing would quietly bring in an older one, and a mistyped date is the likeliest way to ask for it.
Choosing the day the proposal already rests on brings in the rows written for it since (`newer_opening_balances`).

The approvals already ticked stay: they are on lines, and only the balance left beside them moves. Every
position is priced again at the rates of the day the proposal is decided on (`balance_day`). One audit log row
says who did it and which rows the proposal rested on before and after.

##### `clean_title`

```python
def clean_title(text)
```

`text` trimmed and cut at `NOTE_LENGTH`: the one rule for a title a person wrote and for one made from the default name.

##### `column_refusal`

```python
def column_refusal(by)
```

`(code, message)` of why `by` may not write her own column in the phase the proposal is in, else None.

Under Treasury review a column is each review column's (`review_only`); once submitted it is each matrix
member's (`decide_only`), and a column that is review answers (`review_stage_ids`) goes on being its holder's,
who needs `REVIEW` for it, not `DECIDE`. A cell written in the review stage (`_stage`) takes `REVIEW`, one written
in the approval stage takes `DECIDE`. It does not look at the phase itself: asked of a proposal that is neither
under review nor in the matrix, it answers as for the matrix. The one rule of who has buttons in her column:
`_refuse_column_writer` raises it, the page draws its buttons by it, and `carried_answers` suggests by it.

##### `column_users`

```python
def column_users(given=None, departed=None, here=None, review_holders=None)
```

`[(user, tier or None), ...]` for the matrix columns, `tier` being `rbac.tier(user)`.

`given`, `departed`, `here` and `review_holders` are what the reads below return (`seating.read` for `here`,
`holders(rbac.REVIEW, wildcard=False)` for `review_holders`). A caller listing
many batches reads them once for all of them and passes them in; `given` is then everyone who holds the
right, of whom this batch keeps those that belong to it (`seated`), and `departed` lists, by username, the
people who decided here and are not among them, and those whose cells are review answers (`review_stage_ids`)
even when they answered no line.

People who were given the right to decide, in the order of `ApprovalSeat`, a person whose roles have no
place after them, and then by the names of their roles (alphabetical, as a label does; nothing here compares
what a role is called). What a person may do besides deciding (`tier`) does not move the column: the Kadiv
Treasury also proposes and stands where its seat says. Whoever finalizes comes
last, because that column is the decision. People who decided here but are no longer given it
stay visible before the last group (tier None when they hold no
approval scope at all). A person who holds the right only through the
wildcard is one of those: a column once they decide, not before. Whoever
only proposes (Treasury) is the same: a batch submitted before Treasury
stopped deciding keeps its column. So does a demo person in a real batch.

A proposal under review (`status` 'reviewing') has the columns of the Treasury review (`review_columns`),
whatever each holds: a person may hold no scope of `APPROVAL` at all, so her tier can be None.

##### `copy_decisions`

```python
def copy_decisions(from_user, to_user)
```

Make `to_user`'s column a copy of `from_user`'s: a line `from_user` left open is cleared too.

Under review and in the matrix alike: the column is copied onto the one `to_user` may write
(`_refuse_column_writer`), in the stage that column is written in (`_stage`).

##### `currency_positions_for`

```python
def currency_positions_for(user, lines=None, decisions=None)
```

`[CurrencyPosition]` of `user`'s column, one per currency, rupiah first; empty when all of it is rupiah.

Approved is in the currency of the lines, and the balance is what the proposal's cash of that currency (the
balances it rests on, `opening_balance_lines`) is left with once the approved lines paid out of cash are taken
from it (`_cash_ids`): a currency approved with no cash of its own is short by all of it, and so is negative.
Neither needs a rate. The balance is None only when the proposal rests on no balance at all. `lines` and
`decisions` are as for `approved_total_idr_for`.

##### `decide`

```python
def decide(line, by, approved, remark=None)
```

`by`, who sits in the matrix, approves or rejects one line; the remark is optional.

A review column (`review_stage_ids`) answers in the review stage, and its holder may change those cells until the finalize.

##### `decide_all`

```python
def decide_all(by, approved, remark='', *, among, expected)
```

`by` approves, or rejects, the lines with these ids (`among`) in their own column; returns the `AnswerPlan` done.

`among` is the lines the page showed under its search and filter, all pages of them; the caller works it out
with the page's own rules. A line `by` answered the other way is rewritten, one answered the same way is left
as it is, and one ERP paid or cancelled is skipped when approving (`answer_plan`). The column is the one
`review_line` writes under Treasury review and `decide` writes in the matrix, and `_refuse_column_writer` asks
who may. A non-empty `remark` is written on every line answered, the ones already answered this way included.

`expected` is the `token` of the plan the person read; when the lines or what they hold have changed since
(another tab, a sync), nothing is written (`changed`). A plan with nothing to write is refused (`nothing_to_write`).

##### `deciders_done`

```python
def deciders_done()
```

Has every column that decides before the final one answered every line? Only then does the final one have starting answers.

##### `deciders_progress`

```python
def deciders_progress(columns=None)
```

The `DecidersProgress` of the columns that decide before the final one.

The final column has its starting answers and its holders are told it is their turn when they all have
answered every line (`deciders_done`). `columns` is `column_users()` for a caller that has read it already.

##### `decisions_by_cell`

```python
def decisions_by_cell(hidden)
```

`{(line id, user id): LineDecision}`: the cells of this batch's matrix that hold a decision, in one query.

What was answered, stored: nothing a reader is shown that nobody gave. A column of `hidden`
(`hidden_column_ids`) has no cells.

##### `discard`

```python
def discard(by)
```

Throw the proposal away with its lines; the installments stay, free to reuse.

`discard_refusal_for` says who may, at which stage. The audit log says who did it and what went. One already
gone (a second click) is done, not an error.

##### `discard_refusal_for`

```python
def discard_refusal_for(by)
```

Why `by` cannot discard this proposal as a `DiscardRefusal`; None when they can. The one rule of the discard.

`discard`, the Discard button and the list's trash all read it, in the order a reader can act on it: a person
who may discard at all, then a draft (a proposal under review must be returned to draft first), then whether
the draft is empty or `by` submits drafts. Whoever holds the Delete level of `PROPOSALS` (full access does)
is refused nothing: any stage goes, the decisions made on its lines with it. Otherwise only a draft goes, on
purpose: a proposal in review has a column the CEO may have decided in, so taking it back is not Treasury's
call. A holder of `SUBMIT` (the head of Treasury) may discard any draft, a person who only builds proposals
(the Create level) only an empty one, since the lines are shared work.

It reads the status and the lines as they are loaded; `discard` calls it again under the lock.

##### `download_filename`

```python
def download_filename(extension)
```

The name of a file made from this proposal: its title as people see it, then `extension` ('xlsx', 'pdf').

The one rule for every file of a proposal, so the workbook and the PDF of one proposal differ only by their ending.
The title is what the page and the PDF show (`ship_monitor.download_names.file_name` clears what a file name cannot
hold); a title with nothing else left is named by the proposal's number.

##### `drop_opening_balance`

```python
def drop_opening_balance(by, row)
```

Take `row` off what this proposal rests on, at any stage: whoever deletes that allocation decides, not this proposal.

Only the pin of `row` goes. The others keep the rate they were priced at, which `_pin` would price again. A
proposal already submitted then reads one balance less, and none when `row` was its only one. One audit log row
says which rows it rested on before and after, as `unlink_opening_balance` does. Returns whether it rested on
`row`. It asks nothing of `by`: `cash_balance_delete` has asked `CASH_BALANCE` at Delete.

##### `final_column_waits`

```python
def final_column_waits(columns=None)
```

Is the proposal in review with a column ahead of the final one still to answer?

Until then the final column has no starting answers (`starting_answers`), nobody but whoever finalizes reads it
(`hidden_column_ids`), and she is waiting, not late (`unanswered`). `columns` is `column_users()` for a caller that
has read it already.

##### `finalize`

```python
def finalize(by, expected=None)
```

`by`, who may finalize (the CEO), closes the batch; their column becomes the decision.

`expected` is the `starting_digest` the person read; when the answers they start from have changed since (a
column answered the other way), nothing is written (`changed`). None skips the check.

Two batches may hold the same installment while both are in review.
Locking the installments and re-checking under the lock makes the
second finalize that approves an already approved installment fail
whole instead of paying it twice.

A line ERP moved past (`stale_lines`) needs no decision and is never approved here: a paid one was paid before
anyone approved it, which the audit rule `paid_without_approval` must go on finding, and a cancelled one has
no payment to approve. The CEO's approval of such a line, written before ERP moved past it, is dropped, not
turned into a rejection in their name, so the line stays undecided; a cancelled one's installment is free
again. A rejection the CEO wrote themselves stays. Returns the number of approvals dropped.

A line the CEO has not answered takes the answer the columns before hers agreed on (`starting_answers`), which
is written in her column here, as hers. The columns before hers having answered every line is what makes
those answers exist at all, so a proposal where they have not leaves her the lines to decide herself.

##### `get_additional_data`

```python
def get_additional_data()
```

What `auditlog` keeps on each row of this proposal: the stage it was at, which is no column. A delete row reads
it before the events are gone (`audit.batch`), so it says how far the proposal had come when it was thrown away.

##### `has_review_column`

```python
def has_review_column(user, here=None)
```

Does `user` have a column in the review of this proposal now? The answer `review_columns` gives, for one person.

##### `hidden_column_ids`

```python
def hidden_column_ids(viewer, columns=None)
```

Ids of the people whose column `viewer` may not read yet: whoever finalizes, until the columns ahead of hers have answered.

It opens when they all have (`deciders_done`), when the proposal is finalized, and for anyone who finalizes. The
rule of the readers that know who reads: the matrix, its PDF and workbook, the history, the line's answers panel,
the lines marked as disputed, and the AP Agent's team activity and line table. Those that do not (the feed,
`agent_panel`'s moved-since list) are marked `DEBT:`. With no `viewer` nothing is open. `columns` is
`column_users()` for a caller that has read it already: each call builds its users again, and so reads their
access again.

##### `hidden_columns`

```python
def hidden_columns(batches, viewer)
```

`{batch id: ids}` of the columns `viewer` may not read yet in `batches`: the form `without_hidden` and `disputed` take.

##### `idr_by_installment`

```python
def idr_by_installment()
```

`{installment id: IDR amount or None}` for every line, converted once.

##### `is_trial`

```python
def is_trial(here)
```

A trial run: a demo persona made it, so its matrix is the demo people's (`here` is `seating.read()`).

##### `lines_no_longer_paid`

```python
def lines_no_longer_paid()
```

The lines of a recorded batch whose installment is not paid any more; none for any other batch.

Every installment of a recorded batch had a posted payment when it was made, so a line that is unpaid now
means ERP took the payment back (cancelled, reversed, deleted or reset to draft) or its link was released.
An ERP re-issue posted under the same number pays the installment again and is not reported. In a batch
the CEO approved "not paid" is the normal state before the money goes out, so the same question cannot be
asked of it.

##### `matrix_refusal_text`

```python
def matrix_refusal_text()
```

Why this batch has no approval matrix to download, as a sentence; None when it has one.

##### `may_change_lines`

```python
def may_change_lines(by)
```

Whether `by` may change the lines of a draft: the Edit level of `PROPOSALS`. Whether this is a draft is `_lock`'s.

##### `may_choose_balance`

```python
def may_choose_balance(by)
```

Whether `by` may choose the allocation this proposal rests on now: not once it is final, and with `PROPOSALS` Change.

##### `may_set_note`

```python
def may_set_note(by)
```

Whether `by` may change the title of this proposal: at any stage, with `PROPOSALS` Change.

##### `may_unlink_balance`

```python
def may_unlink_balance(by)
```

Whether `by` may take the allocation off this proposal: they may choose it, and a choice or a submit pinned one.

A draft that only takes the balances of today unasked has none pinned, and nothing to unlink.

##### `newer_opening_balances`

```python
def newer_opening_balances()
```

The rows written after the ones this proposal rests on that change what stands on its day, until it is finalized.

Only a proposal with rows pinned (a choice, or one submitted) has any: a draft that takes its balances reads
the newest as it is. For a position it rests on, a newer row is news when it changes the figure or ends the
position before the day, and not when it repeats the figure or only gives it an `expiry_date` after the day:
the figure the approvers saw has not moved. A position it does not rest on is news while it stands on the day.

##### `open_review_columns`

```python
def open_review_columns(reviewer=None)
```

`[(user, lines left)]`: the review columns, the reviewer's own apart, that have lines without an answer.

The submit does not wait for them and their holders may still answer until the finalize: the dialog that submits
names them, and the notice sent at the submit tells them. `reviewer` defaults to the one who started the review.

##### `price_lines`

```python
def price_lines(rates, lines=None)
```

Fill `idr_by_installment` at `rates` from the lines already loaded, with `installment__ap_entry`: no query.

For a caller that lists many batches with one rate book and one prefetch. A caller that loaded this batch's
lines itself (`matrix.lines_of`) passes them as `lines`.

##### `prime_opening_balances`

```python
def prime_opening_balances(batches)
```

Read what the drafts among `batches` take for today once, so a list costs a few queries and not a few per
draft. The caller prefetches `balance_pins`. With two drafts nothing is taken, so nothing is read for them.

##### `prime_week_ordinals`

```python
def prime_week_ordinals(batches)
```

Work out `week_ordinal` of every submitted batch in `batches` with no query.

`batches` must hold every submitted batch of the weeks it spans (the proposal list loads them all): the
order of one week is read from its own members.

##### `record`

```python
def record(by, installments, note='')
```

A recorded batch of `installments`, made by `by`, who proposes payments (Treasury); returns it.

For a list of payments already posted in ERP: ERP has no object for the run they were paid in, so
Treasury's list is the only record. The batch is closed at once, with no decisions and no finalizer, and
takes nothing from the CEO's: an installment the CEO approved, or one on a line of an open batch or of
another recorded batch, is refused, as is one not paid. All or none. `note` is the title Treasury gave it, if any;
the days its payments were posted are not stored, `posted_range` reads them from the payments.

##### `refresh_from_db`

```python
def refresh_from_db(*args, **kwargs)
```

##### `remove_line`

```python
def remove_line(line, by=None)
```

Take one line out of the draft. The installment stays, free to reuse.

##### `remove_lines`

```python
def remove_lines(lines, stages=('draft',), by=None)
```

Take lines out of the proposal under one lock, while it is at one of `stages`. The installments stay, free to reuse.

Staff take lines out of a draft only: a proposal under review is locked for them. The delete of an AP
(`APEntry.delete_imported`) passes `ANY_STATUS`, and the sync (`PaymentBatchLine.take_out_unsubmitted`) a draft
or one under review; the answers given on the lines go with them. The watchers of a draft are told when it
was one (`by` is left out); a proposal at another stage is not a draft.

##### `return_to_draft`

```python
def return_to_draft(by)
```

Unlock a proposal under review, so Treasury may change its lines again. Any `SUBMIT` holder may, a stand-in included.

The decisions of every review column stay: they are on the lines, and come back when a review starts again,
except for the lines whose figures changed meanwhile (`PaymentBatchLine.forget_review`).

##### `review_columns`

```python
def review_columns(reviewer=None, holders=None, here=None)
```

The people with a column in the Treasury review, in matrix order: the holders of `REVIEW`, the reviewer among them if she holds it.

Whoever holds `REVIEW` has one, whatever else she holds: who may review and who may finalize is decided in
Access Control, and the review answers are kept apart from the approval (`LineDecision.stage`). The reviewer
has hers whether or not a seat is hers, but only while she holds `REVIEW`. `reviewer` is the one who started the review, which is
`self.reviewer` unless the review was just returned. `holders` is `holders(rbac.REVIEW, wildcard=False)` and
`here` is `seating.read()`: a caller that lists many batches reads them once and passes them in. The order
is the seats' (`ApprovalSeat`), then the names of the roles and of the people.

##### `review_line`

```python
def review_line(line, by, approved, remark=None)
```

`by` approves or rejects one line of the proposal under review, in her own column; the remark is optional.

Whoever has a column in the review decides (`review_columns`), the reviewer included. Approving a line ERP
paid or cancelled is refused as `decide` does. Returns the `LineDecision`.

##### `review_participant_ids`

```python
def review_participant_ids()
```

Ids of the people who had a column in the review, which the matrix still draws after the submit.

A proposal submitted before the review had several columns has no `ReviewParticipant` row, and its one
review column is the reviewer's, whom the event log names (`reviewed_by_id`).

##### `review_progress`

```python
def review_progress(by=None)
```

`(decided, total)`: the lines `by` has decided, of all the lines here. `by` defaults to the reviewer; with none, nothing is decided.

Submitting asks for the reviewer's count; each other column has her own.

##### `review_stage_ids`

```python
def review_stage_ids()
```

Ids of the people whose cells in the matrix are their review answers: the participants who do not also hold the final approval.

They answer in the review stage until the finalize (`_stage`), and the final column does not wait for them
(`_first_stage`). A participant who also finalizes (`ReviewParticipant.approves_too`) has her own approval cells in
the matrix; her review answers stay as a record.

Read once per instance after the submit: the rows are written at the submit and not changed afterwards, and the
page, the writers and the feed each ask it many times.

##### `seated`

```python
def seated(people, here)
```

The `people` who belong to this batch's matrix: the demo people in a trial run, everyone else in a real one.

# DEBT: only the columns and the cells `submit` fills follow the line; `decide` and `finalize` still accept a
# demo persona on a real batch and a real account on a trial run, so a persona CEO can close a real batch.
# Refusing the other kind there removes it; it needs the persona switch to say which batch it is acting on.

##### `set_line_remark`

```python
def set_line_remark(by, line, remark)
```

Replace the remark on `line` ('' for none), trimmed; refused above `PaymentBatchLine.REMARK_LENGTH`.

Only a draft: one under review is locked for staff. A draft returned from review keeps the answers given
(`return_to_draft`), so the people who watch the draft are told its lines changed and read the remark again.
Whoever may change the lines of a draft writes it, as with `remove_lines`: a draft is shared work, and a
line from before `added_by` was recorded has no one else. One audit log row says who changed it and from
what, as `set_note` does.

##### `set_note`

```python
def set_note(by, note)
```

Replace the title of this proposal, trimmed and cut at `NOTE_LENGTH`; '' goes back to `default_title` (`title`).

At any stage: the title is a label that the PDF of the approval matrix and the monitoring feed read as it
stands, and no decision rests on it. One audit log row says who changed it and from what, as
`choose_opening_balance` does.

##### `stale_lines`

```python
def stale_lines()
```

The lines ERP has moved past, each carrying `erp_state`: 'paid' or 'taken_back'. None for a recorded batch.

A draft or a batch in review: every line whose installment is paid or taken back. A finalized batch: only the
lines the finalizer approved whose payment was taken back, since a paid line there is the money going out and a
rejected one asks nothing of ERP. A recorded batch is `lines_no_longer_paid`'s.

##### `stale_token`

```python
def stale_token(stale)
```

A digest of the lines ERP moved past, `stale` being their `(line pk, erp_state)` pairs.

What the Apply dialog shows is posted back as this digest, so the click finds the same lines the person read.

##### `start_review`

```python
def start_review(by)
```

The head of Treasury (`SUBMIT`) takes the draft into review: it is locked for Treasury and `by` is its reviewer.

Lines can no longer be added, removed or edited until `return_to_draft`, and a matrix with the columns of
everyone who holds `REVIEW` appears (`review_columns`). Any number of drafts may be under review at once, by
one person or several. Starting a review does not give `by` a column: she has one only if she holds `REVIEW`,
and the submit waits for her answers only then. An empty draft is refused (`empty`), as is one holding a line
ERP has moved past (`stale_lines`). Whether the one who starts a review may also finalize is for Access
Control to say: her review answers and her approval are different rows (`LineDecision.stage`).

##### `starting_answers`

```python
def starting_answers()
```

`{line pk: (approved, remark)}`: what the columns before the final one answered alike, once they all answered.

It is what the final column starts from, drawn to whoever finalizes and written as her answer when she answers
a line or finalizes (`finalize`). Not before every one of those columns has answered every line: that is the
lead's call of 18 Nov 2026. Nothing is stored: those columns may still change an answer, and a stored cell
could not be told from one she ticked herself. A line they differ on has none, and she decides it.

##### `starting_digest`

```python
def starting_digest(answers=None)
```

A digest of `starting_answers`, remarks included: what the finalize dialog carries, so a click writes what the person read.

`answers` is what the caller has just read.

##### `submit`

```python
def submit(by)
```

The reviewer sends the proposal under review to the matrix.

`by` must hold `SUBMIT` and be the one who started the review (`reviewer`); Treasury staff cannot submit.
If the reviewer has a column (she holds `REVIEW`), every line needs her decision (`undecided`); one who only
steers has none to complete. None may be one ERP moved past (`stale_lines`), and none
the review approved in every column may be one the CEO approved in another proposal (`already_approved`).
Any number of proposals may wait for approval at once. The other review columns are not waited for.

The column of whoever finalizes gets no cell here. Its starting answers appear once every column that decides
before it has answered every line (`deciders_done`), and are what those columns answered alike
(`starting_answers`): shown to her, written only when she answers a line or finalizes. After this a review
column goes on answering in the review stage until the finalize (`decide`), and who they were is kept
(`ReviewParticipant`).

##### `unanswered`

```python
def unanswered()
```

`[(user, lines left)]`: each column of a proposal in the matrix, the final one included, that has lines still to answer.

Empty outside the matrix. The lines are those that want an answer (`_first_stage`), so a line ERP has moved past
is nobody's to answer.

##### `unlink_opening_balance`

```python
def unlink_opening_balance(by)
```

Take every pinned balance off this proposal, the way back from `choose_opening_balance`.

Same people and same stages as the choice. A draft then takes what it would take unasked (`_auto_rows`); a
proposal already submitted rests on none, and says so. The approvals already ticked stay: they are on lines.
One audit log row says which rows it rested on before and which it reads now. Returns whether anything was
pinned: with none (another tab got there first) nothing happens.

##### `vendor_total_idr`

```python
def vendor_total_idr(vendor_id)
```

`(IDR total, line count)` of the lines of this proposal whose AP is `vendor_id`'s; the total is None if one has no rate.

One query for the vendor's lines, priced as every other figure of the proposal is (`_priced`, `_idr_sum`).

##### `with_starting_answers`

```python
def with_starting_answers(viewer, cells)
```

`cells` (`decisions_by_cell`) and, for `viewer`, who finalizes, what the columns before hers agreed on.

The lines she has not answered carry `starting_answers` as a `LineDecision` that is not saved and has `suggested`
set: drawn to her, nobody else's cells hold them, and nothing here writes them. For the page that draws them; what
is handed on as answered (the PDF, the workbook, a total) is `cells`.

### `class account_payable.models.PaymentBatchBalance`

```python
class PaymentBatchBalance
```

**Bases:** `models.Model`

One balance a payment proposal rests on: a `finance.OpeningBalance` row (one source in one currency) and the rate
it was priced at.

A proposal rests on the rows that stood for its day when it was submitted, one per position. Deleting one of them
takes its pin off first (`PaymentBatch.drop_opening_balance`); `PROTECT` stops any other delete. `rate` is the IDR
one unit was worth then (1 for IDR; None when the currency had no rate), so the IDR figure the approvers saw does
not move with the rate table (`idr`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `OWNER` | - | - |
| `balance` | - | - |
| `batch` | - | - |
| `idr` | - | The balance in IDR at the pinned rate; None when the currency had no rate. |
| `objects` | - | - |
| `rate` | - | - |

### `class account_payable.models.PaymentBatchBalanceManager`

```python
class PaymentBatchBalanceManager
```

**Bases:** `models.Manager`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_queryset` | - |

##### `get_queryset`

```python
def get_queryset()
```

### `class account_payable.models.PaymentBatchEvent`

```python
class PaymentBatchEvent
```

**Bases:** `models.Model`

One thing that happened to a proposal, who did it and when. Never edited or deleted.

The phase of a draft (`PaymentBatch.status`: 'draft' or 'reviewing') is read from the latest review event, and
who started the review (`PaymentBatch.reviewer`) from its `by`. No constraint limits how often a draft is
reviewed and returned.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `KIND_CHOICES` | - | - |
| `REVIEW_KINDS` | - | - |
| `REVIEW_RETURNED` | - | - |
| `REVIEW_STARTED` | - | - |
| `SUBMITTED` | - | - |
| `at` | - | - |
| `audit_prefetch` | - | - |
| `batch` | - | - |
| `by` | - | - |
| `kind` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class account_payable.models.PaymentBatchLine`

```python
class PaymentBatchLine
```

**Bases:** `models.Model`

One installment proposed in one batch. The AP is `installment.ap_entry`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `REMARK_LENGTH` | - | - |
| `added_by` | - | - |
| `batch` | - | - |
| `installment` | - | - |
| `objects` | - | - |
| `remark` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `figures_changed` | The amount or due date of these installments changed under the lines that carry them. |
| `forget_review` | Delete the decisions on the lines of these installments in proposals not yet submitted. |
| `take_out_unsubmitted` | Take the lines of `installments` out of the proposals not submitted yet, a draft or one under review, and |

##### `figures_changed`

```python
def figures_changed(installment_ids, by=None)
```

The amount or due date of these installments changed under the lines that carry them.

The one place that says what follows: the decisions on those lines in proposals not yet submitted are dropped
(`forget_review`), and the watchers of the drafts that hold them are told, `by` left out. Every writer of an
installment's figures calls it.

##### `forget_review`

```python
def forget_review(installment_ids)
```

Delete the decisions on the lines of these installments in proposals not yet submitted.

What a reviewer decided is about the amount and due date the line had; when either changes under an
unsubmitted line the decision no longer stands and the reviewer decides it again. Submitted proposals are
never touched. Called by `figures_changed`.

##### `take_out_unsubmitted`

```python
def take_out_unsubmitted(installments, notice)
```

Take the lines of `installments` out of the proposals not submitted yet, a draft or one under review, and
tell the reviewers whose answers went with them, by `notice`; returns the number of lines.

The watchers of a draft are told that it changed (`PaymentBatch.remove_lines`); a submitted proposal keeps its
lines.

### `class account_payable.models.PaymentBatchLineQuerySet`

```python
class PaymentBatchLineQuerySet
```

**Bases:** `GuardedQuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `disputed` | Lines on which two people answered differently, one approving and another rejecting. |

##### `disputed`

```python
def disputed(hidden)
```

Lines on which two people answered differently, one approving and another rejecting.

A column that has not answered takes no side, so a line waiting on one more person is not disputed. Read the
same way by the proposal list's count and by the page's filter, which is why it is here and not in either.
`hidden` is as for `LineDecisionQuerySet.without_hidden`: those columns take no side either, so a line is not
marked on the word of a column the reader cannot see.

### `class account_payable.models.PaymentBatchQuerySet`

```python
class PaymentBatchQuerySet
```

**Bases:** `GuardedQuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `create_draft` | A new, empty draft made by `by`; any number of drafts may be open at once. |
| `draft_for` | `(draft, made)`: the draft lines go into, made only when this is called, which is when there is a line to add. |
| `drafts` | The proposals in the draft phase: not submitted, and not under review (`PaymentBatch.status` 'draft'). |
| `in_review` | The proposals the CEO is deciding: submitted and not finalized (`PaymentBatch.status` 'in_review'). |
| `labels` | `{pk: label}` for every number in `pks`: how each proposal is named, or `#pk` alone for one that is gone. |
| `newest_first` | The proposals in the order the proposal list shows them: the newest first, the later pk first among equals. |
| `of_kind` | The proposals of the same kind as `by` works in: a trial run (a demo persona's) or a real one. |
| `reviewing` | The proposals a reviewer has locked and not returned or submitted (`PaymentBatch.status` 'reviewing'). |
| `target_draft` | The newest draft-phase proposal of `by`'s kind, or None: where a line goes when its person does not pick a draft. |
| `unsubmitted` | The proposals not submitted yet: a draft or one under review (`PaymentBatch.status` 'draft' or 'reviewing'). |
| `with_posted_range` | Annotate `first_posted_on` and `last_posted_on`: the earliest and the latest day ERP's status log shows a |
| `with_unpaid_lines` | Annotate `unpaid_lines`: for a recorded batch, its lines whose installment is not paid any more. |

##### `create_draft`

```python
def create_draft(by, note='')
```

A new, empty draft made by `by`; any number of drafts may be open at once.

Its title is `note` as the person wrote it; left empty, it starts as `default_title` and is theirs to edit
(`set_note`), so the page, the list and the PDF show what is stored (`PaymentBatch.title`).

##### `draft_for`

```python
def draft_for(by, draft=None, new_note=None)
```

`(draft, made)`: the draft lines go into, made only when this is called, which is when there is a line to add.

`draft` is the one picked, `new_note` (the title, '' for none) asks for a new one instead; with neither it is
`target_draft`, or a new one when there is none. Shared by the list import and the add-to-batch dialog.

##### `drafts`

```python
def drafts()
```

The proposals in the draft phase: not submitted, and not under review (`PaymentBatch.status` 'draft').

##### `in_review`

```python
def in_review()
```

The proposals the CEO is deciding: submitted and not finalized (`PaymentBatch.status` 'in_review').

##### `labels`

```python
def labels(pks)
```

`{pk: label}` for every number in `pks`: how each proposal is named, or `#pk` alone for one that is gone.

##### `newest_first`

```python
def newest_first()
```

The proposals in the order the proposal list shows them: the newest first, the later pk first among equals.

The list, the link that opens its page and the choice of a draft all read it here, so they cannot disagree.

##### `of_kind`

```python
def of_kind(by)
```

The proposals of the same kind as `by` works in: a trial run (a demo persona's) or a real one.

The two have different people for columns (`PaymentBatch.seated`), so a line a real person adds must not land
in a trial draft, nor the reverse.

##### `reviewing`

```python
def reviewing()
```

The proposals a reviewer has locked and not returned or submitted (`PaymentBatch.status` 'reviewing').

##### `target_draft`

```python
def target_draft(by)
```

The newest draft-phase proposal of `by`'s kind, or None: where a line goes when its person does not pick a draft.

A draft belongs to Treasury, not to whoever made it, so `by` does not narrow the answer to their own; only
to the kind they work in (`of_kind`).

##### `unsubmitted`

```python
def unsubmitted()
```

The proposals not submitted yet: a draft or one under review (`PaymentBatch.status` 'draft' or 'reviewing').

##### `with_posted_range`

```python
def with_posted_range()
```

Annotate `first_posted_on` and `last_posted_on`: the earliest and the latest day ERP's status log shows a
payment of the batch turned posted (`ErpPayment.posted_on`); None for both when no payment has one.

One statement for a whole list of batches; `PaymentBatch.posted_range` reads them, and asks the database
itself when the batch did not come from here.

##### `with_unpaid_lines`

```python
def with_unpaid_lines()
```

Annotate `unpaid_lines`: for a recorded batch, its lines whose installment is not paid any more.

Zero for any other batch, where "not paid" is the normal state (see `PaymentBatch.lines_no_longer_paid`).

### `class account_payable.models.PaymentInstrument`

```python
class PaymentInstrument
```

**Bases:** `models.Model`

TT, LC, SKBDN, ... The list is still growing, so a lookup table rather
than choices. Rows are created on first use (`named`), never by migration.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `LC_SKBDN` | - | - |
| `TT` | - | - |
| `name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `canonical` | The one spelling of an instrument's name: punctuation dropped, words spaced once, upper case (`L/C` is `LC`). |
| `named` | - |

##### `canonical`

```python
def canonical(name)
```

The one spelling of an instrument's name: punctuation dropped, words spaced once, upper case (`L/C` is `LC`).

Migration 0082 holds a frozen copy of this rule.

##### `named`

```python
def named(name)
```

### `class account_payable.models.PaymentMethod`

```python
class PaymentMethod
```

**Bases:** `models.Model`

How an LC or SKBDN is paid: out of the company's cash, or by drawing on a facility (`FacilityPayment`).

One row per AP, written when Treasury picks it as the document goes into a payment proposal, and the row is the
choice: one with a `FacilityPayment` draws on that facility, one without is paid out of cash, and no row is a
document nobody has chosen for yet, which cannot enter a proposal. A payable settled by TT has no row, since it is
paid out of cash by definition. It is the plan, not the drawing: the bank opens the document later
(`InstrumentTerms`), and nothing here subtracts anything from the limit of a facility.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ap_entry` | - | - |
| `facility` | - | The facility drawn on; None for cash. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `choose` | Record that `entry`, an LC or SKBDN, is paid out of cash (`facility` None) or by drawing on `facility`. |
| `describe` | How `entry` is paid as a table and the log say it: 'Cash', the facility's name, or '' when nobody chose. |
| `value_of` | How `entry` is paid as the add-to-proposal dialog's choice carries it: '' when nobody chose, 'cash', or the facility's id. |

##### `choose`

```python
def choose(entry, facility=None, by=None)
```

Record that `entry`, an LC or SKBDN, is paid out of cash (`facility` None) or by drawing on `facility`.

Asking for what is chosen already changes nothing. A change is refused once a termin of the AP is in a proposal
that was already submitted: the cash that proposal showed was figured with the old choice, and members decided
against it (the same reason the Excel import freezes an amount there, `services/instrument_import.py`).

##### `describe`

```python
def describe(entry)
```

How `entry` is paid as a table and the log say it: 'Cash', the facility's name, or '' when nobody chose.

##### `value_of`

```python
def value_of(entry)
```

How `entry` is paid as the add-to-proposal dialog's choice carries it: '' when nobody chose, 'cash', or the facility's id.

### `class account_payable.models.PaymentNumberImport`

```python
class PaymentNumberImport
```

**Bases:** `models.Model`

One list of payment numbers sent to the import page: who sent it, when, and what each number became (`rows`).

Written once, when the list has been read, whether it went in or not; a list with no number in it is not
written, and neither is a file that could not be read. `refused` is the code of the refusal when nothing was
imported (an empty or too long list, or a clash found under the lock), and then every row says `refused`. Both
models are append-only, as `PaymentBatchEvent` is: what happened to the proposals afterwards is theirs to say, and a
row keeps the number of the proposal it went to even when that proposal was discarded.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `FILE` | - | - |
| `PASTE` | - | - |
| `SOURCE_CHOICES` | - | - |
| `at` | - | - |
| `by` | - | - |
| `objects` | - | - |
| `refused` | - | - |
| `source` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class account_payable.models.PaymentNumberImportQuerySet`

```python
class PaymentNumberImportQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `newest_first` | The imports as the history reads them: the newest first, the later pk first among equals. |
| `of_kind` | The imports of the same kind as `by` works in, a trial run (a demo persona's) or a real one, as |
| `with_counts` | Each import with how many of its numbers went where: `recorded_count`, `drafted_count`, `left_out_count` |

##### `newest_first`

```python
def newest_first()
```

The imports as the history reads them: the newest first, the later pk first among equals.

Asked for after `with_counts`: a query that counts drops `Meta.ordering`, and the history then came out oldest first.

##### `of_kind`

```python
def of_kind(by)
```

The imports of the same kind as `by` works in, a trial run (a demo persona's) or a real one, as
`PaymentBatchQuerySet.of_kind` tells the proposals apart: an import of one kind points at proposals of that kind.

##### `with_counts`

```python
def with_counts(by)
```

Each import with how many of its numbers went where: `recorded_count`, `drafted_count`, `left_out_count`
(already in a proposal, listed twice, or paying the same installment as another), `added_later_count` (found
in no AP then, and recorded or drafted by an import after it, of the kind `by` works in) and `not_added_count` (every other outcome: a
problem, or the list refused).

Each count is `distinct`: a search by number filters `rows` again after this, which joins them a second time,
and a plain count would then multiply by the numbers that matched.

### `class account_payable.models.PaymentNumberImportRow`

```python
class PaymentNumberImportRow
```

**Bases:** `models.Model`

What one number of an import became: a proposal it went into, a reason it was left out, or why it was refused.

`outcome` is `RECORDED` (in the recorded proposal), `DRAFTED` (in the draft), one of `LEFT_OUT` (`SKIPPED`: already
in another proposal; `SAME_INSTALLMENT`: another number of the list pays the same installment; `REPEATED`: the list
holds the number again), `REFUSED` (the whole list was), or the code of the problem that kept it out
(`services.batch_import.MESSAGES`), which with `REFUSED` is what the pages call not added.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DRAFTED` | - | - |
| `LEFT_OUT` | - | - |
| `NOT_FOUND` | - | - |
| `NUMBER_LENGTH` | - | - |
| `RECORDED` | - | - |
| `REFUSED` | - | - |
| `REPEATED` | - | - |
| `SAME_INSTALLMENT` | - | - |
| `SKIPPED` | - | - |
| `WENT` | - | - |
| `batch` | - | - |
| `batch_number` | - | - |
| `number` | - | - |
| `outcome` | - | - |
| `row` | - | - |
| `run` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `added_by_imports_of_kind` | The rows that went into a proposal (recorded or drafted) in imports of the kind `by` works in: the one rule of |
| `save` | - |

##### `added_by_imports_of_kind`

```python
def added_by_imports_of_kind(by)
```

The rows that went into a proposal (recorded or drafted) in imports of the kind `by` works in: the one rule of
a number "added later", for the history's counts and for the page of an import.

##### `save`

```python
def save(*args, **kwargs)
```

### `class account_payable.models.PaymentPreview`

```python
class PaymentPreview
```

**Bases:** `NamedTuple`

The ERP payments a row writes out (`shown`), and how many the AP has in all (`total`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `more` | - | - |
| `shown` | `list` | - |
| `total` | `int` | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `capped` | At most `count` of `shown`, with `total` kept so `more` counts the payments cut here too. |

##### `capped`

```python
def capped(count)
```

At most `count` of `shown`, with `total` kept so `more` counts the payments cut here too.

Not when that would hide a single payment: the chip standing for it is as tall as its line.

### `class account_payable.models.PaymentProgress`

```python
class PaymentProgress
```

**Bases:** `NamedTuple`

Whole percents of an AP's amount that add up to 100: paid, in a batch, and `remaining`, which is neither.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `in_batch` | `int` | - |
| `paid` | `int` | - |
| `remaining` | `int` | - |

### `class account_payable.models.PricedBalance`

```python
class PricedBalance
```

**Bases:** `NamedTuple`

One balance a proposal reads, as its card and its submit dialog draw it (`PaymentBatch.opening_balance_priced`).

`rate` and `rate_day` are None for rupiah and for a currency without a rate; a pinned row has no `rate_day`.
`carried` is whether the row was written on another day than the one the proposal rests on, and `shared` the other
proposals that rest on the same row.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `carried` | `bool` | - |
| `idr` | `Decimal \| None` | - |
| `rate` | `Decimal \| None` | - |
| `rate_day` | `object` | - |
| `row` | `OpeningBalance` | - |
| `shared` | `list` | - |

### `class account_payable.models.Project`

```python
class Project
```

**Bases:** `models.Model`

Identitas tipis satu kode proyek, dipakai sebagai target link ETL AP.

Bentuknya meniru `finance.Project`: cuma `code` (identitas) dan
`name` (keterangan bebas, boleh kosong). Sengaja tidak FK ke
`finance.CenterData` -- `CenterData` mencakup lebih dari sekadar proyek
(juga pos anggaran dan sumber dana), dan `account_payable` butuh kamus
proyeknya sendiri karena sumbernya bisa macam-macam: ETL AP, entri manual,
atau sinkron dari model proyek app lain di kemudian hari.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `name` | - | - |
| `objects` | - | - |

### `class account_payable.models.ProjectSource`

```python
class ProjectSource
```

**Bases:** `ERPSourceBase`

The ERP `project_project` row this `Project` was made from by the AP ETL.

What it guards is that the `Project` came from ETL at all. Markers written
while the ETL read only the first Reference segment point at a payment
instead (`source_table` `account_move`, `source_id` the payment id): that
key broke once one payment could make two projects, since both markers
would claim the same source row.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `project` | - | - |

### `class account_payable.models.Purged`

```python
class Purged
```

**Bases:** `NamedTuple`

What `APEntry.purge_unpayable` took out: the ERP ids of the payments, and whether the AP went with them.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `entry_gone` | `bool` | - |
| `payments` | `frozenset` | - |

### `class account_payable.models.ReviewParticipant`

```python
class ReviewParticipant
```

**Bases:** `models.Model`

A person who had a column in the Treasury review of a proposal when it was submitted.

Written at `PaymentBatch.submit`, one row per person, so who they were stays true when the people who hold
`REVIEW` change. From then on they answer in the review stage and keep their column in the matrix
(`PaymentBatch.review_participant_ids`, `review_stage_ids`). A proposal submitted before the review had several
columns has no row, and only its reviewer's column is kept (the reviewer's own review answers are what tell it
from a proposal nobody had a column in: `_reviewer_before_participants`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `approves_too` | - | - |
| `batch` | - | - |
| `user` | - | - |

### `class account_payable.models.TiePair`

```python
class TiePair
```

**Bases:** `NamedTuple`

One suggested tie (`APEntry.suggest_ties`): `difference` is what the payment paid above (+) or below (-) the installment and `covers`.

`covers` are the other installments a posted payment larger than its installment also pays (`ErpPayment.also_pays`).
`displaces` are payments not posted yet that hold `installment` by an automatic tie that fits badly; the posted
payment takes it and they go back to waiting for a match.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `covers` | `tuple` | - |
| `difference` | `Decimal` | - |
| `displaces` | `tuple` | - |
| `installment` | `Installment` | - |
| `payment` | `ErpPayment` | - |

### `class account_payable.models.UpasStage`

```python
class UpasStage
```

**Bases:** `models.Model`

One stage of the UPAS of a document: the bank pays the seller at `started_on` and the company repays it at `due_on`.

A document has as many stages as the sheet has rows for it, each with its own dates. `settled_on` is the day the
company repaid the bank, empty while it is owed; the days a stage runs and the days left are counted when the page
is drawn, since the second changes every day. `document_status` is the Status Dokumen of the stage's own row.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_cost` | - | - |
| `age_days` | - | Days from the start to today. Counted when asked, never stored. |
| `days_left` | - | Days from today to the due day, negative once it has passed. Counted when asked, never stored. |
| `document` | - | - |
| `document_status` | - | - |
| `due_on` | - | - |
| `estimated_cost` | - | - |
| `length_days` | - | Days from the start to the due day. |
| `settled_on` | - | - |
| `settlement_amount` | - | - |
| `started_on` | - | - |

### `class account_payable.models.Vendor`

```python
class Vendor
```

**Bases:** `models.Model`

One legal entity an AP pays. Found again by an ERP partner it holds (`sources`) or a name (`aliases`).

It holds as many ERP partners as ERP split the entity into, and two partners are one vendor when they give the
same tax number. `services.vendor_matching.resolve_vendor` is the one place that looks a vendor up, makes one or
joins two. The codes ERP gave it (`erp_codes`) describe the vendor and never find it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `id` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `payment_terms` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `absorb` | Take everything that points at `other`, a vendor of the same entity, then delete `other`. |
| `group` | `by` says vendor `other` (an id) is vendor `keep` written another way: `absorb` it, and log it as theirs. |
| `record_review` | `by`, Treasury, checks this vendor: notes it, opens `findings`, closes the open anomalies `close`. |
| `tax_numbers` | The tax numbers (NPWP) of the ERP partners this vendor holds, each once, sorted. |

##### `absorb`

```python
def absorb(other)
```

Take everything that points at `other`, a vendor of the same entity, then delete `other`.

Its APs, reviews, aliases, ERP partners, codes, Obligo lines and bank documents become this vendor's, so nothing Treasury
recorded is lost. Cannot be undone: the two stay one vendor, and `other.name` lives on as an alias. Its
payment terms come along when this vendor has none.

##### `group`

```python
def group(keep, other, by)
```

`by` says vendor `other` (an id) is vendor `keep` written another way: `absorb` it, and log it as theirs.
Returns a `Grouped`.

What the page of lookalikes offers, as `record_review` is what the page of a vendor offers. It asks for the
Delete level of `VENDORS`, not Edit: a vendor goes, with every link to it, and the merge cannot be undone.
The audit log keeps the name of the vendor that went, the one that stays and the number of APs that moved. ERP
is not touched: the next sync finds the partners of both under this vendor.

##### `record_review`

```python
def record_review(by, note='', findings=(), close=())
```

`by`, Treasury, checks this vendor: notes it, opens `findings`, closes the open anomalies `close`.

A review with neither is the vendor checked and found in order, so it is
refused while an anomaly is still open: the history would say "nothing
found" beside one. Closing needs a note, the follow-up that closed it.
The lock keeps two reviews from closing one anomaly twice.

##### `tax_numbers`

```python
def tax_numbers()
```

The tax numbers (NPWP) of the ERP partners this vendor holds, each once, sorted.

### `class account_payable.models.VendorAlias`

```python
class VendorAlias
```

**Bases:** `models.Model`

A name a vendor goes by, so the next file row or ERP payment naming it finds the same vendor.

`key` is the name as `document_key` reads a number: letters and digits only, lowercased, so "PT. Abc" and
"PT ABC" are one alias. A name means one vendor (UNIQUE); a vendor may have many names, and the admin adds the
spellings the files use. Written by `vendor_matching.resolve_vendor` for every vendor it finds or makes by name.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `key` | - | - |
| `vendor` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class account_payable.models.VendorAnomaly`

```python
class VendorAnomaly
```

**Bases:** `models.Model`

Something Treasury found wrong with a vendor, open until a later review closes it.

The finding is free text: which anomalies matter is what the prototype is
for, so it has no kinds yet. The vendor is the opening review's.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `closed_in` | - | - |
| `finding` | - | - |
| `objects` | - | - |
| `opened_in` | - | - |
| `vendor` | - | - |

### `class account_payable.models.VendorAnomalyQuerySet`

```python
class VendorAnomalyQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `closed_since` | - |
| `open` | - |

##### `closed_since`

```python
def closed_since(when)
```

##### `open`

```python
def open()
```

### `class account_payable.models.VendorDistinct`

```python
class VendorDistinct
```

**Bases:** `models.Model`

Treasury's answer that two vendors whose names read alike are two vendors, so the pair is not offered again.

A pair, so a row of its own and not a column of either vendor: `vendor_a` is the lower id, which `pair` puts first,
and one row says it for both sides. The offer itself is read from the names (`services.vendor_lookalikes`) and
stored nowhere. Grouping them instead is `Vendor.group`, which leaves no pair behind: there is one vendor.

The answer "two" does not outlive a tax number the two share: when ERP gives them one, the sync joins them
(`Vendor.absorb`) and the answer goes with the vendor that goes.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `decided_at` | - | - |
| `decided_by` | - | - |
| `objects` | - | - |
| `vendor_a` | - | - |
| `vendor_b` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `carry` | What was said of `gone`, a vendor about to be absorbed by `keeper`, holds of `keeper` now: the rows that name |
| `mark` | `by` says vendors `x` and `y` (ids) are not the same vendor; saying it again changes nothing. |
| `pair` | The two vendor ids in the order a row keeps them. |

##### `carry`

```python
def carry(gone, keeper)
```

What was said of `gone`, a vendor about to be absorbed by `keeper`, holds of `keeper` now: the rows that name
`gone` go with it, and the pairs they made are made again with `keeper` (not the pair of the two themselves).

##### `mark`

```python
def mark(x, y, by)
```

`by` says vendors `x` and `y` (ids) are not the same vendor; saying it again changes nothing.

##### `pair`

```python
def pair(x, y)
```

The two vendor ids in the order a row keeps them.

### `class account_payable.models.VendorErpCode`

```python
class VendorErpCode
```

**Bases:** `models.Model`

A code ERP gave this vendor on a payment (`account_payment.receiver_id`). Metadata, never a key.

A vendor holds none, one or several, and one code may sit on two vendors: of the partners paid, 31 of 1,746
carry two codes or more and 35 of 1,721 codes sit on two partners or more (ERP, 20 Oct 2026). What the code
means in ERP is not confirmed, so `vendor_matching.resolve_vendor` never finds a vendor by it.

The payments that carried the code point back here (`ErpPayment.vendor_code`), so a vendor's codes are read from
this table and the code of a payment from the payment, with no scan of one to answer the other.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `MARKS` | - | - |
| `code` | - | - |
| `mark` | - | `'AD'` or `'AS'` when the code ends so, else `''`. The ending itself; `mark_label` is the reading of it, which |
| `mark_label` | - | What the badge of a payment says for its `mark`: Goods or Services, '' when the code ends in neither. |
| `vendor` | - | - |

### `class account_payable.models.VendorReview`

```python
class VendorReview
```

**Bases:** `models.Model`

One manual check of a vendor by Treasury: who, when, and what they noted.

Never edited nor deleted, so a vendor's history stays whole. Who opened or
closed an anomaly, and when, is read from here: `VendorAnomaly` keeps no
pair of its own. Made by `Vendor.record_review`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `note` | - | - |
| `reviewed_at` | - | - |
| `reviewed_by` | - | - |
| `vendor` | - | - |

### `class account_payable.models.VendorSource`

```python
class VendorSource
```

**Bases:** `models.Model`

This ERP partner belongs to this vendor.

A vendor holds one of these per partner: ERP often lists one entity as two partners, one for services and one
for goods, and the sync finds the vendor by the partner first (`vendor_matching.resolve_vendor`). A partner
belongs to one vendor only (`partner` is one-to-one). Partners that give the same tax number are the same
entity, so their vendors are one: only the sync keeps them on one vendor, since a CHECK cannot read other rows.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `objects` | - | - |
| `partner` | - | - |
| `vendor` | - | - |

### `class account_payable.models.VendorStanding`

```python
class VendorStanding(paid_count: int, open_count: int, total: Decimal, paid: Decimal, remaining: Decimal, no_rate: int)
```

What a vendor's invoices (its APs that are open or paid) stand at: how many of each, and three sums in rupiah.

`total` is what the invoices come to, `paid` what has gone out on them and `remaining` what is left; the last two
are the columns of an AP list (`with_idr_progress`), so a vendor reads what its own APs add up to. `no_rate` is how
many of the invoices have no rate to rupiah and are in none of the three.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `no_rate` | `int` | - |
| `open_count` | `int` | - |
| `paid` | `Decimal` | - |
| `paid_count` | `int` | - |
| `remaining` | `Decimal` | - |
| `total` | `Decimal` | - |

### `account_payable.models.aging_start_sql`

```python
def account_payable.models.aging_start_sql()
```

The SQL twin of `APEntry.aging_start`: an expression for the day an AP's age counts from.

A query that ages or tests the age of an AP aliases this (`.alias(aging_day=aging_start_sql())`).

### `account_payable.models.ranking_order`

```python
def account_payable.models.ranking_order()
```

The terms the AP list is put in order by, the heaviest first, on the aliases `APEntryQuerySet.ranked` makes. The
one place the order is written: `ranked` orders by it and `list_figures` numbers the rows of the list by it.

### `account_payable.models.rule_in_force`

```python
def account_payable.models.rule_in_force(rows, day)
```

The row of `rows` (tuples whose first item is the day the rule starts, oldest first) that holds on `day`, None before the first.

A rule holds until the next one starts, as `AgingRule` and `AnswerDeadline` both say.

### `account_payable.models.weight_tier`

```python
def account_payable.models.weight_tier(weight)
```

'low', 'medium' or 'high' for an `APEntry.weight`; None for an AP without one.

## `account_payable.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CurrencyChoice` | The currency chips: a symbol typed in any case in a saved link is the symbol stored, as the old form's `iexact` read it. |
| `InstrumentChoice` | The instrument chips, with `none` for the APs that have no instrument, which is not the same as any. |
| `KindChoice` | The Goods, Services and Other chips: an AP holding both vendor code endings is in Goods and in Services. |
| `LedgerSearch` | The text of the AP list's search box: one phrase, looked for where `_filter_entries` looks for it. |
| `ScfScope` | Which APs a table lists by whether they are SCF (`services.scf`): the two picks hold every AP between them. |
| `StatusScope` | Which APs a table lists by how their money went out: Not paid until the reader picks another. |
| `VendorFilter` | The vendor a link from the vendor's page asks for: a chip beside the table, not a control of the panel. |
| `VendorRow` | One row of the vendor list: the vendor, what its invoices stand at and what it is flagged for, and its latest verification. |

| Function | Ringkasan |
| :--- | :--- |
| `abc_analytics_dashboard` | ABC Classification Dashboard |
| `agent_figure` | The rows one figure of an AP Agent card was counted from, the columns it reads highlighted. |
| `agent_source` | A row the AP Agent cites, on the page that shows it now, with the row as the fragment. |
| `allocation_day_label` | `2026-11-10 · Rp 5.000.000 Kas BNI, USD 1.000`: a day and what stands on it, each row as the card writes it. |
| `analytics_stage` | The APs one payment stage of one period counts, which the stages tile's proof and bar open. |
| `ap_add` | Treasury adds one non-ERP payable by hand (an LC, SKBDN, ...): one full installment. |
| `ap_add_suggest` | Up to `SUGGESTION_LIMIT` vendor names or project codes holding `q`, for the Add AP form's suggestions. |
| `ap_attention` | What waits for Treasury to look at (`services.attention`): payments the sync held out of the AP list, payments |
| `ap_attention_rows` | Only the table of `ap_attention`: the answer to a page number. |
| `ap_batch_rows` | One page of the APs selected for a batch, with what each would add: the body of the add-to-batch dialog. |
| `ap_entry_apply_ties` | Treasury confirms the ties the AP's page suggested, with one button, and comes back to that page. |
| `ap_entry_delete` | The holder of the Delete level of `rbac.LC` deletes a payable that was added here, with its installments. |
| `ap_entry_detail_view` | One AP: its ERP payments, installments and risk. For payment approval members and analytics readers. |
| `ap_entry_edit` | The holder of the Edit level of `rbac.LC` changes a payable that was added here (an LC, SKBDN, ...): the Add AP form, filled in with what it holds. |
| `ap_entry_list` | AP entries with search, filters and pagination; treasury also builds batches here. |
| `ap_entry_panel` | One AP in a modal: its facts and installments. Treasury edits the installments still free to change. |
| `ap_entry_rows` | Only the table of `ap_entry_list`: the answer to a page number, so the filter panel above it stays as it is. |
| `ap_entry_selectable` | The ids select all picks: every AP the list's filters keep that can still go into a batch, not only the page on screen. |
| `ap_entry_table_spec` | The AP list as a table: its head, the filters of its panel and its page foot are all read from here. |
| `ap_erp_payment_rows` | Only the table of `ap_erp_payments`: the answer to a page number, so the panel above it stays as it is. |
| `ap_erp_payments` | The ERP payments of one AP, filter panel and table, as the answer to the lazy load inside the AP modal or on the AP's detail page, and to its Apply Filter. |
| `ap_erp_payments_page` | The ERP payments of one AP as a page of its own, for a browser that runs no scripts. |
| `ap_instrument_import` | Where the Add AP page posts treasury's LC/SKBDN Excel file; every row goes in, or none. |
| `ap_instrument_open` | The holder of the Edit level of `rbac.LC` records that the bank opened an LC or SKBDN, with what it holds against it. |
| `ap_instrument_opened` | The LC and SKBDN the bank opened, with the collateral, expiry and status it holds for each (`_register_rows`). |
| `ap_instrument_register` | The LC and SKBDN still outstanding: the bank has not opened them (`_register_rows`). |
| `ap_instrument_template` | - |
| `ap_instrument_unopen` | The holder of the Edit level of `rbac.LC` takes back that the bank opened a document: it is outstanding again. |
| `ap_sync_erp` | Treasury pulls draft payments, and re-reads synced ones, now instead of waiting for the ETL run. |
| `ap_sync_erp_status` | - |
| `batch_lines_table_spec` | The lines of a draft or a recorded proposal as a table, ten to a page, with the component's own numbered foot. |
| `batch_table_spec` | The proposal list as a table; the people offered under "Created by" are those who made one of `batches`. |
| `benford_analytics_dashboard` | Benford Analysis Dashboard |
| `chart_data_api` | Generic chart data API endpoint |
| `commitment_analytics_api` | Commitment Analytics API endpoint |
| `commitment_analytics_dashboard` | Commitment Analytics Dashboard |
| `concentration_analytics_dashboard` | Concentration Analytics Dashboard |
| `currency_analytics_api` | Currency Analytics API endpoint |
| `currency_analytics_dashboard` | Currency Analytics Dashboard |
| `data_quality_api` | Data Quality API endpoint |
| `data_quality_dashboard` | Data Quality Dashboard |
| `delete_confirm_text` | What the Delete AP button asks before it posts: the installments that go with the AP, and what its `DeletionPlan` takes with it (the proposals it leaves, the answers lost with its lines, the manual payments with their total). |
| `discard_confirm_text` | The question the Discard button asks before it deletes a proposal named `label` (`PaymentBatch.label`), which holds `line_count` lines. |
| `duplicate_analytics_dashboard` | Duplicate Detection Dashboard |
| `erp_payments_table_spec` | The ERP payments of one AP as a table; `summary` is `APEntry.erp_payment_summary()` of that AP. |
| `executive_kpi_api` | Executive KPI API endpoint |
| `executive_kpi_dashboard` | Executive KPI Dashboard - First page management sees |
| `executive_narrative_api` | Executive Narrative API endpoint |
| `executive_narrative_dashboard` | Executive Narrative Dashboard |
| `forecast_analytics_api` | Forecast Analytics API endpoint |
| `forecast_analytics_dashboard` | Forecast Analytics Dashboard |
| `get_cached_analytics` | Get cached analytics data or compute if expired |
| `import_notes` | What a logged import says of its numbers, read from its rows: the one place the words come from, so the page |
| `installment_manual_payment` | Treasury records an approved LC/SKBDN installment as paid, or takes that back. |
| `main_dashboard` | Main Executive Dashboard combining everything |
| `open_ap_schedule` | What the open APs still owe per day in IDR, for the cash flow timeline. |
| `payment_batch_action` | Every state change of one batch, chosen by the `action` field. |
| `payment_batch_add` | The selected APs into a draft payment proposal; answers JSON for the dialog. |
| `payment_batch_allocation_days` | The days an allocation can be chosen from that match `q`, newest first: the source of the dropdown on the card. |
| `payment_batch_detail` | Draft: Treasury's line list. Under Treasury review, in review and finalized: the approval matrix. Recorded: the line list, closed. |
| `payment_batch_due_rows` | Only the table of answers due on `payment_batch_list`: the answer to its Group by and page numbers. Without an |
| `payment_batch_history` | What happened to a proposal, in order of time: who did what, when. A page that only reads, open to whoever opens the proposal. |
| `payment_batch_import` | Treasury's weekly list of payment numbers, pasted or uploaded. |
| `payment_batch_import_history` | Only the history table of `payment_batch_import`: the answer to a page number, a search or a sort. |
| `payment_batch_import_run` | One import as it was logged: who sent it, when, and what each number became. |
| `payment_batch_import_template` | - |
| `payment_batch_lines` | Every line of one batch, for the dialog that confirms all of them, asked for when that dialog opens. |
| `payment_batch_list` | Every proposal, drafts included; which to look at is for the reader to filter. |
| `payment_batch_matrix_pdf` | The whole approval matrix of a batch in review or finalized, as a PDF: who may open the page may download it. |
| `payment_batch_rows` | Only the table of `payment_batch_list`: the answer to a page number, so the filter panel above it stays as it is. |
| `payment_batch_vendor_invoices` | The invoices (APs) of one vendor of a proposal, paid or not: what opens under the vendor of a matrix line. |
| `payment_batch_xlsx` | The lines of a proposal at any stage, draft and recorded included, as a workbook: who may open the page may download it. |
| `places_of_run` | The places the numbers of a logged import went, as the columns of the box and of the page of the import. |
| `recommendations_api` | Recommendations API endpoint |
| `recommendations_dashboard` | AI Recommendations Dashboard |
| `risk_analytics_dashboard` | Risk Analytics Dashboard with search, filter, and pagination |
| `risk_heatmap_view` | Age (days since treasury received the document) against IDR amount. |
| `scf_scope` | - |
| `status_scope` | The status control of the AP list and of a vendor's AP table, declared once so the two cannot differ. |
| `ties_token` | A digest of the pairs shown to treasury, which the confirmation posts back. |
| `vendor_analytics_api` | Vendor Analytics API endpoint |
| `vendor_analytics_dashboard` | Vendor Analytics Dashboard |
| `vendor_aps` | Only the APs table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is. |
| `vendor_detail` | One vendor, in two tabs: its APs, and Treasury's anomalies with every verification. |
| `vendor_distinct` | Treasury says the two vendors are not the same, so the pair is not offered again (`VendorDistinct.mark`). |
| `vendor_group` | Treasury says `other` is the same vendor as `keep`, written another way: its APs move to `keep` (`Vendor.group`). |
| `vendor_history` | Only the history table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is. |
| `vendor_list` | The vendors Treasury verifies: those with an open anomaly first, then the ones still owed most. |
| `vendor_review` | Treasury records one verification of a vendor, one action per button. |
| `vendor_rows` | Only the table of `vendor_list`: the answer to a page number, so the filter panel above it stays as it is. |
| `vendor_table_spec` | The vendor list as a table. |
| `vendor_trend_api` | Vendor trend API endpoint |
| `warm_default_list` | Work out the list a person gets by opening it with no filter, so the first one to open it after the data changed |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ALLOCATION_DAYS` | - | - |
| `BALANCE_REFRESH` | - | - |
| `BATCH_LINES_PER_PAGE` | - | - |
| `BATCH_ROWS_PER_PAGE` | - | - |
| `BATCH_STATUSES` | - | - |
| `DECISION_REFRESH` | - | - |
| `DEFAULT_STATUS_PICK` | - | - |
| `DEFAULT_VIEW` | - | - |
| `DISPUTED` | - | - |
| `DRAFT_REFRESH` | - | - |
| `DRAFT_SEARCH_ABOVE` | - | - |
| `ENTRIES_PER_PAGE` | - | - |
| `ERP_PAYMENTS_PAGE_SIZE` | - | - |
| `ERP_PAYMENTS_TABLE_ID` | - | - |
| `FIGURES` | - | - |
| `IMPORTS_PER_PAGE` | - | - |
| `IN_PLACE_ACTIONS` | - | - |
| `LINES_SWAP` | - | - |
| `LINE_REFRESH` | - | - |
| `LINE_STATES` | - | - |
| `LINK_CHOICES` | - | - |
| `MATRIX_CHUNK` | - | - |
| `MAX_RESUMES` | - | - |
| `NOTHING_TICKED` | - | - |
| `NOTHING_TO_SPLIT` | - | - |
| `NO_ANOMALY_PICKED` | - | - |
| `NO_FINDING` | - | - |
| `NO_PAYMENT_METHOD` | - | - |
| `PAID_TO_VENDOR` | - | - |
| `PANEL_CHUNK` | - | - |
| `PANEL_ROWS_FIELD` | - | - |
| `PANEL_STATUSES` | - | - |
| `PAYMENT_SEARCH_FIELDS` | - | - |
| `PLACE_NUMBERS` | - | - |
| `PROPOSALS_PER_PAGE` | - | - |
| `SCF_ALL` | - | - |
| `SCF_PICKS` | - | - |
| `SEEN_IN_PLACE_ACTIONS` | - | - |
| `STALE_TICK` | - | - |
| `STATUS_PICKS` | - | - |
| `SUBMIT_ACTIONS` | - | - |
| `SUGGESTION_LIMIT` | - | - |
| `UNKNOWN_ACTION` | - | - |
| `VENDORS_PER_PAGE` | - | - |
| `VENDOR_APS_PER_PAGE` | - | - |
| `VENDOR_INVOICES_SHOWN` | - | - |
| `VENDOR_REVIEWS_PER_PAGE` | - | - |
| `VOUCHER_VIEW` | - | - |
| `answer_deadline_table_spec` | - | - |
| `attention_table_spec` | - | - |
| `import_history_table_spec` | - | - |
| `logger` | - | - |

### `class account_payable.views.CurrencyChoice`

```python
class CurrencyChoice(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

The currency chips: a symbol typed in any case in a saved link is the symbol stored, as the old form's `iexact` read it.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `read` | - |

##### `read`

```python
def read(params)
```

### `class account_payable.views.InstrumentChoice`

```python
class InstrumentChoice(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

The instrument chips, with `none` for the APs that have no instrument, which is not the same as any.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `class account_payable.views.KindChoice`

```python
class KindChoice(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

The Goods, Services and Other chips: an AP holding both vendor code endings is in Goods and in Services.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `class account_payable.views.LedgerSearch`

```python
class LedgerSearch(param, *, label='', lookup=(), default=None, help_text='', in_panel=True)
```

**Bases:** `Filter`

The text of the AP list's search box: one phrase, looked for where `_filter_entries` looks for it.

Not a `Search` and not a column of the table's query box: the text reaches into the ERP payments, the vendor and the
projects of an AP, which no one column holds, and a join to them would show an AP once for each payment that matches.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `kind` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |
| `read` | - |

##### `apply`

```python
def apply(queryset, value)
```

##### `read`

```python
def read(params)
```

### `class account_payable.views.ScfScope`

```python
class ScfScope(param, *, choices, default, aliases=None, none_found='', **kwargs)
```

**Bases:** `ChoiceScope`

Which APs a table lists by whether they are SCF (`services.scf`): the two picks hold every AP between them.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `class account_payable.views.StatusScope`

```python
class StatusScope(param, *, choices, default, aliases=None, none_found='', **kwargs)
```

**Bases:** `ChoiceScope`

Which APs a table lists by how their money went out: Not paid until the reader picks another.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `class account_payable.views.VendorFilter`

```python
class VendorFilter(param, *, label='', lookup=(), default=None, help_text='', in_panel=True)
```

**Bases:** `Filter`

The vendor a link from the vendor's page asks for: a chip beside the table, not a control of the panel.

DEBT: the list has no control that picks one vendor; this filter is reached from the vendor's own page, and the Ledger search
finds a piece of a name among payees and projects too. `Choice(related_model=)` becomes a text box beyond `CHOICE_MAX` vendors
and its value is text where `vendor` holds an id, but the searchable combobox (`js/shared/combobox.js`, remote mode) can be the
control: a `<select name="vendor">` in the filter form sends the id, and `data-combobox-src` reads `{results: [{id, label}], truncated}`
from any endpoint. Missing are that endpoint, which no route of `account_payable/urls.py` is for vendors, and a filter kind in
`ship_monitor/tables` that draws the combobox from a `Filter`. A `vendor_search` view with its route and that filter kind remove it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `kind` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |
| `context` | - |
| `read` | - |

##### `apply`

```python
def apply(queryset, value)
```

##### `context`

```python
def context(value)
```

##### `read`

```python
def read(params)
```

### `class account_payable.views.VendorRow`

```python
class VendorRow(vendor: Vendor, anomalies: int, standing: VendorStanding | None, last: VendorReview | None)
```

One row of the vendor list: the vendor, what its invoices stand at and what it is flagged for, and its latest verification.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `anomalies` | `int` | - |
| `last` | `VendorReview \| None` | - |
| `never_verified` | - | - |
| `open_anomaly` | - | - |
| `standing` | `VendorStanding \| None` | - |
| `vendor` | `Vendor` | - |

### `account_payable.views.abc_analytics_dashboard`

```python
def account_payable.views.abc_analytics_dashboard(request)
```

ABC Classification Dashboard

### `account_payable.views.agent_figure`

```python
def account_payable.views.agent_figure(request, pk, section, index)
```

The rows one figure of an AP Agent card was counted from, the columns it reads highlighted.

### `account_payable.views.agent_source`

```python
def account_payable.views.agent_source(request, kind, row_id)
```

A row the AP Agent cites, on the page that shows it now, with the row as the fragment.

Worked out when the link is clicked, not when the report was written: by
then an AP may have moved pages in the ranked list, or left it. An open AP
lands on its page of the list; one no longer open, and every installment or
ERP payment, lands on the AP's own page. A submitted batch lands on the batch
list. The fragment is the row's id, which the page highlights.

### `account_payable.views.allocation_day_label`

```python
def account_payable.views.allocation_day_label(day, rows)
```

`2026-11-10 · Rp 5.000.000 Kas BNI, USD 1.000`: a day and what stands on it, each row as the card writes it.

### `account_payable.views.analytics_stage`

```python
def account_payable.views.analytics_stage(request, period, stage)
```

The APs one payment stage of one period counts, which the stages tile's proof and bar open.

### `account_payable.views.ap_add`

```python
def account_payable.views.ap_add(request)
```

Treasury adds one non-ERP payable by hand (an LC, SKBDN, ...): one full installment.

A save returns to the page the window was opened on, as Edit AP does (`_page_opened_from`).

### `account_payable.views.ap_add_suggest`

```python
def account_payable.views.ap_add_suggest(request)
```

Up to `SUGGESTION_LIMIT` vendor names or project codes holding `q`, for the Add AP form's suggestions.

Both tables grow with ERP, so the page asks for the few that match what is typed instead of carrying all.
`unknown` is true when nothing is listed and saving what was typed would not find an existing one: a project by
its code, a vendor as `resolve_vendor` finds it, which is why "pt abc" finds "PT. Abc" on save while a search of
the names does not.

### `account_payable.views.ap_attention`

```python
def account_payable.views.ap_attention(request)
```

What waits for Treasury to look at (`services.attention`): payments the sync held out of the AP list, payments
in an AP that ERP reads as no payable, approvals on hold, the lines of an Obligo list that the payments do
not bear out, the documents of a facility usage list that the APs and ERP do not bear out, and vendors whose names read alike
(`vendor_group` and `vendor_distinct` answer those).

Read by the people who sync, who see everything but the vendors and Facility usage, by those who answer vendors, who
see only those, and by those who read Facility usage, who see only its documents; the AP list links here while
anything waits for the reader. A row of an Obligo line opens the Obligo page for whoever may read it.

### `account_payable.views.ap_attention_rows`

```python
def account_payable.views.ap_attention_rows(request)
```

Only the table of `ap_attention`: the answer to a page number.

### `account_payable.views.ap_batch_rows`

```python
def account_payable.views.ap_batch_rows(request)
```

One page of the APs selected for a batch, with what each would add: the body of the add-to-batch dialog.

A POST because the ids of a large selection do not fit a URL. Selected APs
that can no longer be added come back in `dropped` so the dialog forgets them.
The total of the ticks rides along; `only=total` answers with just the total,
for a tick that changes nothing else on screen. The open drafts the lines can go to ride along with the rows
(`_draft_choices`), since the dialog picks one next to them.

### `account_payable.views.ap_entry_apply_ties`

```python
def account_payable.views.ap_entry_apply_ties(request, pk)
```

Treasury confirms the ties the AP's page suggested, with one button, and comes back to that page.

The pairs are worked out again here (`APEntry.suggest_ties`); what the browser sends is only the digest of
the ones it showed (`ties_token`). A POST after everything was tied, from a second click or a second tab,
tells so and changes nothing.

### `account_payable.views.ap_entry_delete`

```python
def account_payable.views.ap_entry_delete(request, pk)
```

The holder of the Delete level of `rbac.LC` deletes a payable that was added here, with its installments.

The refusal reads as the AP window draws it (`APEntry.deletion_refusal`), and comes back as a message on the page
the button was pressed on. The form posts the `token` of what its dialog listed; a delete that finds something else
there does nothing and says so.

### `account_payable.views.ap_entry_detail_view`

```python
def account_payable.views.ap_entry_detail_view(request, pk)
```

One AP: its ERP payments, installments and risk. For payment approval members and analytics readers.

Treasury reviews a split the sync could not match here, so the people in
the approval flow reach it without reading the analytics.

### `account_payable.views.ap_entry_edit`

```python
def account_payable.views.ap_entry_edit(request, pk)
```

The holder of the Edit level of `rbac.LC` changes a payable that was added here (an LC, SKBDN, ...): the Add AP form, filled in with what it holds.

Only an open AP made by the form or the import (`is_imported`) opens: ERP decides every other. A save returns to the
page the window was opened on, filter and page included: the page is read from the Referer of the opening click
and rides in the form as `next`, since the Referer of the save is this page itself. Its installments are edited in
the AP window; the due date field is here only while the AP has the single installment that the date moves
(`free_installment`).

### `account_payable.views.ap_entry_list`

```python
def account_payable.views.ap_entry_list(request)
```

AP entries with search, filters and pagination; treasury also builds batches here.

### `account_payable.views.ap_entry_panel`

```python
def account_payable.views.ap_entry_panel(request, pk)
```

One AP in a modal: its facts and installments. Treasury edits the installments still free to change.

A save that fails is answered with the same panel holding what was typed
and the reasons; nothing has been written by then. `?readonly` shows treasury
the panel as everyone else sees it, for pages that only look at an AP.
The ERP payments an installment holds are written under it. The others are
not in this answer: they arrive as their own lazy fragment
(`ap_erp_payments`), a page at a time.

A POST with an `action` is one of treasury's moves between ERP payments and
installments (`_panel_action`); the panel comes back drawn again with what
it did as the toast text.

### `account_payable.views.ap_entry_rows`

```python
def account_payable.views.ap_entry_rows(request)
```

Only the table of `ap_entry_list`: the answer to a page number, so the filter panel above it stays as it is.

The answer to the skeleton of the list is the table with that panel written beside it, which counts the kinds and every
AP, so it is worked out as the page works it out.

### `account_payable.views.ap_entry_selectable`

```python
def account_payable.views.ap_entry_selectable(request)
```

The ids select all picks: every AP the list's filters keep that can still go into a batch, not only the page on screen.

### `account_payable.views.ap_entry_table_spec`

```python
def account_payable.views.ap_entry_table_spec(*, choices, kind_counts=None, may_select=False, may_open=False, selectable_url='')
```

The AP list as a table: its head, the filters of its panel and its page foot are all read from here.

`choices` is `(currency symbols, instrument names)` the filters offer, `kind_counts` how many APs each kind chip
would show. The filters are spelled as the old search form spelled them (`q`, `status`, `currency`, `instrument`,
`vendor`, and `kind` for the chips that were links), so a saved link still filters; `view` and the page number are
not filters and ride on every link. A link that names no status opens on Not paid; `status=` and `all` in a saved link are every status, and
`cancelled` or `unrecognised` is the third pick (`status_scope`). A value of a saved link that matches nothing leaves no rows (see `Choice`).
`selectable_url` is where the select-all box asks for the ids it picks.

### `account_payable.views.ap_erp_payment_rows`

```python
def account_payable.views.ap_erp_payment_rows(request, pk)
```

Only the table of `ap_erp_payments`: the answer to a page number, so the panel above it stays as it is.

### `account_payable.views.ap_erp_payments`

```python
def account_payable.views.ap_erp_payments(request, pk)
```

The ERP payments of one AP, filter panel and table, as the answer to the lazy load inside the AP modal or on the AP's detail page, and to its Apply Filter.

### `account_payable.views.ap_erp_payments_page`

```python
def account_payable.views.ap_erp_payments_page(request, pk)
```

The ERP payments of one AP as a page of its own, for a browser that runs no scripts.

The AP's detail page only asks for its block by script, so it links here from a `<noscript>`. The table's filter
and page links come back to this address; with scripts on, a page number still swaps only the table.

### `account_payable.views.ap_instrument_import`

```python
def account_payable.views.ap_instrument_import(request)
```

Where the Add AP page posts treasury's LC/SKBDN Excel file; every row goes in, or none.

The file's form lives on the Add AP page, so an address opened by itself leads there.

### `account_payable.views.ap_instrument_open`

```python
def account_payable.views.ap_instrument_open(request, pk)
```

The holder of the Edit level of `rbac.LC` records that the bank opened an LC or SKBDN, with what it holds against it.

The same window changes the terms of one already opened. All three may stay empty: saving is what says it is opened,
so the document leaves the outstanding list. A save returns to the page the window was opened on
(`_page_opened_from`).

### `account_payable.views.ap_instrument_opened`

```python
def account_payable.views.ap_instrument_opened(request)
```

The LC and SKBDN the bank opened, with the collateral, expiry and status it holds for each (`_register_rows`).

### `account_payable.views.ap_instrument_register`

```python
def account_payable.views.ap_instrument_register(request)
```

The LC and SKBDN still outstanding: the bank has not opened them (`_register_rows`).

### `account_payable.views.ap_instrument_template`

```python
def account_payable.views.ap_instrument_template(request)
```

### `account_payable.views.ap_instrument_unopen`

```python
def account_payable.views.ap_instrument_unopen(request, pk)
```

The holder of the Edit level of `rbac.LC` takes back that the bank opened a document: it is outstanding again.

### `account_payable.views.ap_sync_erp`

```python
def account_payable.views.ap_sync_erp(request)
```

Treasury pulls draft payments, and re-reads synced ones, now instead of waiting for the ETL run.

Only starts the run, which outlives this request; the page asks
`ap_sync_erp_status` how far it got.

### `account_payable.views.ap_sync_erp_status`

```python
def account_payable.views.ap_sync_erp_status(request)
```

### `account_payable.views.batch_lines_table_spec`

```python
def account_payable.views.batch_lines_table_spec(columns)
```

The lines of a draft or a recorded proposal as a table, ten to a page, with the component's own numbered foot.

The rows are objects that `_matching_lines` has already narrowed by the search and the state filter, so no column
carries a filter. `columns` is what the component draws the head from. The approval matrix is no table of the
component (one column per person, the totals above the lines, a pane with a height and a scroll memory): it draws its
own rows in chunks.

### `account_payable.views.batch_table_spec`

```python
def account_payable.views.batch_table_spec(batches)
```

The proposal list as a table; the people offered under "Created by" are those who made one of `batches`.

The rows are objects, not a queryset: `status` is derived from timestamps and, for an unsubmitted proposal, from
its events (`PaymentBatch.status`), and a copy of that rule in SQL could drift from it.

### `account_payable.views.benford_analytics_dashboard`

```python
def account_payable.views.benford_analytics_dashboard(request)
```

Benford Analysis Dashboard

### `account_payable.views.chart_data_api`

```python
def account_payable.views.chart_data_api(request)
```

Generic chart data API endpoint

### `account_payable.views.commitment_analytics_api`

```python
def account_payable.views.commitment_analytics_api(request)
```

Commitment Analytics API endpoint

### `account_payable.views.commitment_analytics_dashboard`

```python
def account_payable.views.commitment_analytics_dashboard(request)
```

Commitment Analytics Dashboard

### `account_payable.views.concentration_analytics_dashboard`

```python
def account_payable.views.concentration_analytics_dashboard(request)
```

Concentration Analytics Dashboard

### `account_payable.views.currency_analytics_api`

```python
def account_payable.views.currency_analytics_api(request)
```

Currency Analytics API endpoint

### `account_payable.views.currency_analytics_dashboard`

```python
def account_payable.views.currency_analytics_dashboard(request)
```

Currency Analytics Dashboard

### `account_payable.views.data_quality_api`

```python
def account_payable.views.data_quality_api(request)
```

Data Quality API endpoint

### `account_payable.views.data_quality_dashboard`

```python
def account_payable.views.data_quality_dashboard(request)
```

Data Quality Dashboard

### `account_payable.views.delete_confirm_text`

```python
def account_payable.views.delete_confirm_text(label, installments, plan, currency)
```

What the Delete AP button asks before it posts: the installments that go with the AP, and what its `DeletionPlan` takes with it (the proposals it leaves, the answers lost with its lines, the manual payments with their total).

### `account_payable.views.discard_confirm_text`

```python
def account_payable.views.discard_confirm_text(label, status, line_count)
```

The question the Discard button asks before it deletes a proposal named `label` (`PaymentBatch.label`), which holds `line_count` lines.

A draft holds no decision. Any other stage is deleted by whoever holds the Delete level of `PROPOSALS`, with the decisions made on its
lines. Either way the question says how many lines go.

### `account_payable.views.duplicate_analytics_dashboard`

```python
def account_payable.views.duplicate_analytics_dashboard(request)
```

Duplicate Detection Dashboard

### `account_payable.views.erp_payments_table_spec`

```python
def account_payable.views.erp_payments_table_spec(summary, may_link=False)
```

The ERP payments of one AP as a table; `summary` is `APEntry.erp_payment_summary()` of that AP.

`may_link` adds the Actions column that ties a payment to an installment, for treasury only; everyone else reads
the same six columns. A payment that pays an installment is let go from the installment's own row in the AP
window, so there is no control for that here.

Newest first, undated last, until an order is chosen in the Sort by menu or a head is pressed: the Date head once
for oldest first, twice for newest first, three times for the table's own order again. The state chips offer only the states this AP has (02 §3),
each with its count, so a state ERP sent that this module does not know is
still one click away.

The Amount column has no total: the rows can hold payments in a dead state (`DEAD_STATES`) beside the live ones,
and a sum over them would add both.

The date, voucher and amount columns take no filter of their own: the box
for the payment or voucher number is on the first column, and a date range
was not asked for.

### `account_payable.views.executive_kpi_api`

```python
def account_payable.views.executive_kpi_api(request)
```

Executive KPI API endpoint

### `account_payable.views.executive_kpi_dashboard`

```python
def account_payable.views.executive_kpi_dashboard(request)
```

Executive KPI Dashboard - First page management sees

### `account_payable.views.executive_narrative_api`

```python
def account_payable.views.executive_narrative_api(request)
```

Executive Narrative API endpoint

### `account_payable.views.executive_narrative_dashboard`

```python
def account_payable.views.executive_narrative_dashboard(request)
```

Executive Narrative Dashboard

### `account_payable.views.forecast_analytics_api`

```python
def account_payable.views.forecast_analytics_api(request)
```

Forecast Analytics API endpoint

### `account_payable.views.forecast_analytics_dashboard`

```python
def account_payable.views.forecast_analytics_dashboard(request)
```

Forecast Analytics Dashboard

### `account_payable.views.get_cached_analytics`

```python
def account_payable.views.get_cached_analytics(cache_key, compute_func, timeout=3600)
```

Get cached analytics data or compute if expired

### `account_payable.views.import_notes`

```python
def account_payable.views.import_notes(run, *, may_attend, leave_out=(), with_button=True)
```

What a logged import says of its numbers, read from its rows: the one place the words come from, so the page
right after the import and the page of that import in the history say the same.

`{'later': the numbers a later import added, 'left_out': the sentence naming the proposals that held payments (or ''), 'rows': {row pk: message}}` for each
number not added, the message without the number (the page prints it apart), and `'attention'`, the `(url, count)`
of the Needs attention page filtered to the numbers of the list that wait there now (and how many wait: the filter
holds fewer when they do not fit the box), or `None` when none do, the
reader does not open that page (`may_attend`) or `with_button` is off. `leave_out` are numbers not to tell (the ones waiting for ERP).

Read live: a payment the sync held may have been filed since, a number asked of ERP may have come in, and the
words say what is true now. A row that went to a proposal says nothing here.

### `account_payable.views.installment_manual_payment`

```python
def account_payable.views.installment_manual_payment(request, pk)
```

Treasury records an approved LC/SKBDN installment as paid, or takes that back.

### `account_payable.views.main_dashboard`

```python
def account_payable.views.main_dashboard(request)
```

Main Executive Dashboard combining everything

### `account_payable.views.open_ap_schedule`

```python
def account_payable.views.open_ap_schedule(request)
```

What the open APs still owe per day in IDR, for the cash flow timeline.

Served from this app so its access rule decides who sees AP figures there,
and so the timeline reads AP without its app importing this one.

### `account_payable.views.payment_batch_action`

```python
def account_payable.views.payment_batch_action(request, pk)
```

Every state change of one batch, chosen by the `action` field.

The acting person is always the one that acts: a decision lands in
that person's own column, whatever else the form says.

### `account_payable.views.payment_batch_add`

```python
def account_payable.views.payment_batch_add(request)
```

The selected APs into a draft payment proposal; answers JSON for the dialog.

The draft is the one the dialog picked, else the newest one (`_read_picker`), and a new draft is made only once
there is something to put in it. When every open draft is under review and the post did not ask for a new one,
nothing is written and the answer carries the code `drafts_locked` and the reviewer's name, for the dialog to ask
before it posts again.
Each AP brings the installments and remainder its override names, or its
default. All in one transaction: one rejected AP leaves nothing behind. A
refusal lists the APs that can no longer be added, so the dialog drops them
and keeps the rest of the selection.

### `account_payable.views.payment_batch_allocation_days`

```python
def account_payable.views.payment_batch_allocation_days(request)
```

The days an allocation can be chosen from that match `q`, newest first: the source of the dropdown on the card.

The answer is the contract of `data-combobox-src` (`finance.views.center_search`): `results` as `{id, label}` and
`truncated` when more days match than `ALLOCATION_DAYS`. What is searched is the label of the day, so a day, an amount
and the name of a source all find it. The page itself carries the one day it rests on.

### `account_payable.views.payment_batch_detail`

```python
def account_payable.views.payment_batch_detail(request, pk)
```

Draft: Treasury's line list. Under Treasury review, in review and finalized: the approval matrix. Recorded: the line list, closed.

The same address answers the rows of the matrix alone when it carries `rows` (the next chunk, which a scroll asks
for, or `lines` read again after an answer), and takes the post of the dialog that writes an allocation.

### `account_payable.views.payment_batch_due_rows`

```python
def account_payable.views.payment_batch_due_rows(request)
```

Only the table of answers due on `payment_batch_list`: the answer to its Group by and page numbers. Without an
endpoint of its own the table asked the page, and the whole page was drawn inside the table's wrapper.

### `account_payable.views.payment_batch_history`

```python
def account_payable.views.payment_batch_history(request, pk)
```

What happened to a proposal, in order of time: who did what, when. A page that only reads, open to whoever opens the proposal.

### `account_payable.views.payment_batch_import`

```python
def account_payable.views.payment_batch_import(request)
```

Treasury's weekly list of payment numbers, pasted or uploaded.

Payments posted in ERP become a recorded batch, the others go into the draft the page picked, else the newest
one (a new one when none is open), and a list with both makes both (see `services.batch_import`). What cannot be added (a transfer that pays
no supplier, a payment ERP cancelled, a payable with no room for an installment) does not hold the rest back: the
page stays open and lists it with the reason. A payment already in a proposal is left out and the message links that
proposal, so sending a list again, or one that overlaps an earlier list, only adds what is new. A posted payment
on a line of a draft is the exception: the line leaves the draft and the payment is recorded.
A number the app does not hold starts the ERP sync (`_ask_erp_for`); the page keeps those numbers in its box and
sends them again by itself when the sync has ended, at most `MAX_RESUMES` times.
A picked draft that is not a draft any more imports nothing; the numbers of the list, pasted or in the file, come
back in the box for another pick (`_read_picker`).
The two forms of the page post to this view; `numbers` tells the pasted one apart.

### `account_payable.views.payment_batch_import_history`

```python
def account_payable.views.payment_batch_import_history(request)
```

Only the history table of `payment_batch_import`: the answer to a page number, a search or a sort.

### `account_payable.views.payment_batch_import_run`

```python
def account_payable.views.payment_batch_import_run(request, pk)
```

One import as it was logged: who sent it, when, and what each number became.

A page that only reads, so it asks the View level as the page of a proposal does, and shows the imports of the
kind the reader works in (a trial run's or a real one's).

### `account_payable.views.payment_batch_import_template`

```python
def account_payable.views.payment_batch_import_template(request)
```

### `account_payable.views.payment_batch_lines`

```python
def account_payable.views.payment_batch_lines(request, pk)
```

Every line of one batch, for the dialog that confirms all of them, asked for when that dialog opens.

The page draws one page of the lines and the dialogs confirm the whole batch, so the page does not carry the
whole list for a dialog that may never open. Read by whoever reads the page. With a matrix, each line also
carries the reader's own decision, as the finalize dialog lists it, or as the reviewer's submit dialog does
while the proposal is under Treasury review.

### `account_payable.views.payment_batch_list`

```python
def account_payable.views.payment_batch_list(request)
```

Every proposal, drafts included; which to look at is for the reader to filter.

### `account_payable.views.payment_batch_matrix_pdf`

```python
def account_payable.views.payment_batch_matrix_pdf(request, pk)
```

The whole approval matrix of a batch in review or finalized, as a PDF: who may open the page may download it.

### `account_payable.views.payment_batch_rows`

```python
def account_payable.views.payment_batch_rows(request)
```

Only the table of `payment_batch_list`: the answer to a page number, so the filter panel above it stays as it is.

### `account_payable.views.payment_batch_vendor_invoices`

```python
def account_payable.views.payment_batch_vendor_invoices(request, pk, vendor_id)
```

The invoices (APs) of one vendor of a proposal, paid or not: what opens under the vendor of a matrix line.

Only a vendor that has a line in this proposal is answered, so the address cannot be used to list any vendor. The
ones not paid come first. Each carries what has gone out when only part of it has (`with_payment_progress`).

### `account_payable.views.payment_batch_xlsx`

```python
def account_payable.views.payment_batch_xlsx(request, pk)
```

The lines of a proposal at any stage, draft and recorded included, as a workbook: who may open the page may download it.

### `account_payable.views.places_of_run`

```python
def account_payable.views.places_of_run(run, leave_out=(), texts=None)
```

The places the numbers of a logged import went, as the columns of the box and of the page of the import.

One place for each of the recorded proposal, the draft and the numbers not added, in that order; a place with
nothing in it is left out. Each is `{'kind', 'count', 'batch', 'numbers', 'more', 'all_numbers_text'}`, `kind` being
the outcome of its rows, `numbers` the first `PLACE_NUMBERS` of them in list order, `more` how many that leaves out
and `all_numbers_text` every one of them, one to a line, for the button that copies them: a proposal also has its `lines` and
`total_idr`, which are what the column shows of it, and the numbers not added have their `errors` as
`[(row, words)]`. A proposal discarded since has no column. `leave_out` are numbers not to count (the ones waiting
for ERP, which the page sends again by itself).

### `account_payable.views.recommendations_api`

```python
def account_payable.views.recommendations_api(request)
```

Recommendations API endpoint

### `account_payable.views.recommendations_dashboard`

```python
def account_payable.views.recommendations_dashboard(request)
```

AI Recommendations Dashboard

### `account_payable.views.risk_analytics_dashboard`

```python
def account_payable.views.risk_analytics_dashboard(request)
```

Risk Analytics Dashboard with search, filter, and pagination

### `account_payable.views.risk_heatmap_view`

```python
def account_payable.views.risk_heatmap_view(request)
```

Age (days since treasury received the document) against IDR amount.

### `account_payable.views.scf_scope`

```python
def account_payable.views.scf_scope()
```

### `account_payable.views.status_scope`

```python
def account_payable.views.status_scope()
```

The status control of the AP list and of a vendor's AP table, declared once so the two cannot differ.

An address that names `cancelled` or `unrecognised`, as a saved link written for the old status filter does, opens the third pick.

### `account_payable.views.ties_token`

```python
def account_payable.views.ties_token(pairs)
```

A digest of the pairs shown to treasury, which the confirmation posts back.

The pairs themselves are never read from the browser: `ap_entry_apply_ties` works them out again, and
applies them only if they still digest to this, so an AP that moved since the page was drawn is not tied blind.

### `account_payable.views.vendor_analytics_api`

```python
def account_payable.views.vendor_analytics_api(request)
```

Vendor Analytics API endpoint

### `account_payable.views.vendor_analytics_dashboard`

```python
def account_payable.views.vendor_analytics_dashboard(request)
```

Vendor Analytics Dashboard

### `account_payable.views.vendor_aps`

```python
def account_payable.views.vendor_aps(request, pk)
```

Only the APs table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is.

### `account_payable.views.vendor_detail`

```python
def account_payable.views.vendor_detail(request, pk)
```

One vendor, in two tabs: its APs, and Treasury's anomalies with every verification.

Read by the people who read an AP's page; only Treasury records (`vendor_review`). The history table is built only
on its own tab.

### `account_payable.views.vendor_distinct`

```python
def account_payable.views.vendor_distinct(request, first, second)
```

Treasury says the two vendors are not the same, so the pair is not offered again (`VendorDistinct.mark`).

### `account_payable.views.vendor_group`

```python
def account_payable.views.vendor_group(request, keep, other)
```

Treasury says `other` is the same vendor as `keep`, written another way: its APs move to `keep` (`Vendor.group`).

### `account_payable.views.vendor_history`

```python
def account_payable.views.vendor_history(request, pk)
```

Only the history table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is.

### `account_payable.views.vendor_list`

```python
def account_payable.views.vendor_list(request)
```

The vendors Treasury verifies: those with an open anomaly first, then the ones still owed most.

### `account_payable.views.vendor_review`

```python
def account_payable.views.vendor_review(request, pk)
```

Treasury records one verification of a vendor, one action per button.

`checked`: looked and found nothing; `anomaly`: a finding; `close`: an open
anomaly followed up. Each is one `Vendor.record_review`.

### `account_payable.views.vendor_rows`

```python
def account_payable.views.vendor_rows(request)
```

Only the table of `vendor_list`: the answer to a page number, so the filter panel above it stays as it is.

### `account_payable.views.vendor_table_spec`

```python
def account_payable.views.vendor_table_spec(counts=None)
```

The vendor list as a table.

The rows are objects, not a queryset (`VendorRow`): each joins what the vendor owes, its open anomalies and its
latest verification, which come from three queries, so the search and the "Show" filter read the objects. The search box is `q` and the box is `show`, as the old search form
and tabs spelled them, so a saved link keeps working. `counts` is how many vendors each "Show" option would leave.

### `account_payable.views.vendor_trend_api`

```python
def account_payable.views.vendor_trend_api(request)
```

Vendor trend API endpoint

### `account_payable.views.warm_default_list`

```python
def account_payable.views.warm_default_list()
```

Work out the list a person gets by opening it with no filter, so the first one to open it after the data changed
does not wait for it.

Called where the list was just forgotten and no person waits: by the sync, and by a file upload of LC/SKBDN. The
passes over every AP that `_explorer` makes for that request (the order, the counts beside the kind chips, and the
row of sums) are made now and kept under the same keys, because they are built by the same functions and the same day. A list with a
filter, a list read after `list_memory.TTL` or after midnight, and one read after a writer that only forgets is still
worked out when someone asks. It never raises: a list that is not warm is only slower, and what asked must not fail
(the test that reads the page after a warm is what shows a warm that fills nothing).

## `account_payable.services`

### `account_payable.services.abc_analytics`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ABCAnalyticsService` | - |

#### `class account_payable.services.abc_analytics.ABCAnalyticsService`

```python
class ABCAnalyticsService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `abc_dashboard` | - |

###### `abc_dashboard`

```python
def abc_dashboard()
```

### `account_payable.services.attention`

What waits for Treasury to look at, for the attention page and the count on the AP list.

Eight kinds, from seven sources. A payment the sync holds back has no `ErpPayment`, so `HeldErpPayment` is the only
record of it. A payment already behind an AP that ERP reads as no payable (`ErpPayment.kind`) is still in the
ledger when something holds the AP (a submitted payment proposal, a payment recorded as paid, a plan of Treasury's
own); the sync removes the rest (`APEntry.purge_unpayable`, asked by `APEntryLoader._purge_no_payable`). A payment
that sits beside one of the other kind (with a partner, or without) is marked by the sync (`ErpPayment.misjoined_since`)
while Treasury's work on it keeps it there. Two are read from the installments: one the CEO approved whose payment ERP
took back (the approval is on hold), and one on a line of a recorded proposal whose payment ERP took back since (the
proposal says more went out than did). Both leave by themselves when a payment is tied to the installment again.

The sixth is no leftover of the sync: a line of an Obligo list that stands whose BTD is on no payment yet, or only on a
payment of another vendor (`obligo_check.Verdict.problem`), or that leaves its vendor or its due date empty
(`ObligoLine.gaps`). Either the bank wrote the number or the vendor wrongly, or the payment has not come in, or whoever
pasted the list did not know the rest. It leaves by itself when the line is corrected or filled in, the list is replaced
or deleted, or a payment that fits comes in. Nothing is stored for the last three kinds.

The seventh is two vendors whose names read alike (`vendor_lookalikes`): ERP wrote one company two ways, and only Treasury
can say whether it is one vendor (it is a row only for whoever holds `rbac.VENDORS` at Edit). It leaves when they are grouped (`Vendor.group`) or marked as two
(`VendorDistinct`), and when a name is corrected they no longer read alike. Only the answer is stored.

The eighth is a document of a facility usage list that stands that the APs or ERP do not bear out (`facility_usage_check`): no AP
for it, an AP only the sync made, an AP of another vendor or project, an AP not marked opened or due another day, a repaid
UPAS stage with no debit in ERP, or a debit in ERP for a document the bank lists as not repaid. It is a row for whoever
reads Facility usage (`rbac.FACILITY` at View) and leaves by itself when the AP is typed, corrected or marked opened, the
sync reads the debit, or the list is replaced or deleted. Nothing is stored for it.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Waiting` | One row of the attention table, whichever source it came from. |

| Function | Ringkasan |
| :--- | :--- |
| `action` | What Treasury does about a held payment. The APs of a document the sync holds twice it joins by itself; when it |
| `held_approvals` | Installments the CEO approved whose payment ERP took back (`InstallmentQuerySet.taken_back`). |
| `held_payments` | The payments the sync holds back, oldest first. |
| `ledger_payments` | The live ERP payments behind an AP that ERP reads as no payable, with the AP they sit under. |
| `lookalike_pairs` | The pairs of vendors whose names read alike and that Treasury has not said are two, the most alike first. |
| `misjoined_payments` | The live ERP payments the sync keeps in an AP beside a payment of the other kind because Treasury made something of them. |
| `named` | What a held payment waits on, as Treasury finds it: the remainder's number, the APs that hold its document with |
| `obligo_lines` | The lines of the Obligo lists that stand (`ObligoList.standing_on`) that have a problem or leave a cell empty, |
| `taken_back_records` | Installments on a line of a recorded proposal that are not paid any more: ERP took the payment back or let it go. |
| `usage_findings` | What the APs and ERP do not bear out of the documents of the facility usage lists that stand (`FacilityUsageList.standing_on`), |
| `waiting_count` | How many rows wait for Treasury, the eight kinds together (see `waiting_rows` for which are built). |
| `waiting_rows` | Every payment that waits, the held ones first: the rows of the attention table. |
| `why` | The reason a payment is held, with what it waits on in brackets: the words of a row here and of the import page. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DOCUMENT_TWICE_SETTLE` | - | - |
| `HELD_APPROVAL_ACTION` | - | - |
| `HELD_APPROVAL_WHY` | - | - |
| `HELD_NAMED` | - | - |
| `HOLD_ACTIONS` | - | - |
| `HOLD_WHY` | - | - |
| `LEDGER_ACTION` | - | - |
| `LEDGER_REASONS` | - | - |
| `LOOKALIKE_ACTION` | - | - |
| `LOOKALIKE_WHY` | - | - |
| `MISJOINED_ACTIONS` | - | - |
| `MISJOINED_WHY` | - | - |
| `OBLIGO_ACTIONS` | - | - |
| `OBLIGO_GAPS_ACTION` | - | - |
| `TAKEN_BACK_RECORD_ACTION` | - | - |
| `TAKEN_BACK_RECORD_WHY` | - | - |
| `USAGE_ACTIONS` | - | - |

#### `class account_payable.services.attention.Waiting`

```python
class Waiting(key: str, number: str, vendor: str, amount: Decimal | None, currency: str, day: date | None, voucher: str, why: str, action: str, entry_id: int | None, since: datetime | None, batch_id: int | None = None, obligo_id: int | None = None, href: str = '', vendors: tuple[Vendor, Vendor] | None = None)
```

One row of the attention table, whichever source it came from.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `action` | `str` | - |
| `amount` | `Decimal \| None` | - |
| `batch_id` | `int \| None` | - |
| `currency` | `str` | - |
| `day` | `date \| None` | - |
| `entry_id` | `int \| None` | - |
| `href` | `str` | - |
| `key` | `str` | - |
| `number` | `str` | - |
| `obligo_id` | `int \| None` | - |
| `since` | `datetime \| None` | - |
| `vendor` | `str` | - |
| `vendors` | `tuple[Vendor, Vendor] \| None` | - |
| `voucher` | `str` | - |
| `why` | `str` | - |

#### `account_payable.services.attention.action`

```python
def account_payable.services.attention.action(held)
```

What Treasury does about a held payment. The APs of a document the sync holds twice it joins by itself; when it
cannot (`APEntry.absorb_refusal`), the row says why, since a person settles that on the AP pages.

#### `account_payable.services.attention.held_approvals`

```python
def account_payable.services.attention.held_approvals()
```

Installments the CEO approved whose payment ERP took back (`InstallmentQuerySet.taken_back`).

#### `account_payable.services.attention.held_payments`

```python
def account_payable.services.attention.held_payments()
```

The payments the sync holds back, oldest first.

#### `account_payable.services.attention.ledger_payments`

```python
def account_payable.services.attention.ledger_payments()
```

The live ERP payments behind an AP that ERP reads as no payable, with the AP they sit under.

#### `account_payable.services.attention.lookalike_pairs`

```python
def account_payable.services.attention.lookalike_pairs()
```

The pairs of vendors whose names read alike and that Treasury has not said are two, the most alike first.

#### `account_payable.services.attention.misjoined_payments`

```python
def account_payable.services.attention.misjoined_payments()
```

The live ERP payments the sync keeps in an AP beside a payment of the other kind because Treasury made something of them.

#### `account_payable.services.attention.named`

```python
def account_payable.services.attention.named(held)
```

What a held payment waits on, as Treasury finds it: the remainder's number, the APs that hold its document with
their vendor and where each came from, or the number and state of each payment it was counted against (a posted
one cannot be lowered, so the state matters). Nothing for a hold that waits on none.

#### `account_payable.services.attention.obligo_lines`

```python
def account_payable.services.attention.obligo_lines()
```

The lines of the Obligo lists that stand (`ObligoList.standing_on`) that have a problem or leave a cell empty,
oldest first, each with its `verdict`. In memory, since which lines have a problem is found by comparing them with
the payments.

#### `account_payable.services.attention.taken_back_records`

```python
def account_payable.services.attention.taken_back_records()
```

Installments on a line of a recorded proposal that are not paid any more: ERP took the payment back or let it go.

#### `account_payable.services.attention.usage_findings`

```python
def account_payable.services.attention.usage_findings()
```

What the APs and ERP do not bear out of the documents of the facility usage lists that stand (`FacilityUsageList.standing_on`),
one finding each, oldest document first. In memory, since which documents have a finding is found by comparing them
with the register and the debits (a few queries however many documents there are).

#### `account_payable.services.attention.waiting_count`

```python
def account_payable.services.attention.waiting_count(*, payments, lookalikes, usage=False)
```

How many rows wait for Treasury, the eight kinds together (see `waiting_rows` for which are built).

#### `account_payable.services.attention.waiting_rows`

```python
def account_payable.services.attention.waiting_rows(*, payments, lookalikes, usage=False)
```

Every payment that waits, the held ones first: the rows of the attention table.

The payments and approvals are rows for whoever syncs from ERP (`payments`), the vendors whose names read alike for
whoever answers them (`lookalikes`, `rbac.VENDORS`), the documents of the facility usage lists for whoever reads those
(`usage`, `rbac.FACILITY`), so the caller says which to build; none unless asked.

A row is built only when a reader slices or iterates it out, so the page builds its own 25.

#### `account_payable.services.attention.why`

```python
def account_payable.services.attention.why(held)
```

The reason a payment is held, with what it waits on in brackets: the words of a row here and of the import page.

### `account_payable.services.batch_import`

A weekly list of ERP payment numbers into a payment proposal.

ERP has no object for the run a weekly list paid together, so Treasury's list is the only record of it. Each row is
the `Number Payment` of an ERP payment (O15). The list comes pasted (numbers split by new lines, commas or tabs, as Excel
copies a column or a row) or as an .xlsx; either is read into `(row, number)` pairs and everything after that is one
path. What the list becomes follows its payments:

* all posted in ERP: a recorded batch (`PaymentBatch.record`), closed at once, since the money is out and nobody has
  a decision left to make;
* none posted: lines in the newest draft proposal (`add_installments`), a new one when there is none, for the head of Treasury to review and submit;
* a mix: both at once, the posted ones recorded and the rest in the draft. A batch with paid lines in the approval
  matrix is not made: the matrix has a cell for every line, and a paid line has nothing left to decide.

A payment of the list that has no installment is given one the way the sync gives it (`APEntry.derive_installments`,
`derive_installments_of_paid`): of its own amount, so a payable with no termin, a termin paid on its own, an LC or a
SKBDN need no step by hand.

A list can be sent again, or overlap an earlier one, and sending it does no harm: a number listed twice is one payment,
and a payment whose installment already sits in a proposal (an earlier list's, one under review, one in review at
the CEO, a CEO approval) is left out and reported with the proposal that holds it (the row of the log keeps it). The same goes for a number that
cannot be added at all
(`Problem`): O15 is also a transfer between accounts, a bank fee, a payment ERP cancelled, or a payment of an AP with
no room for an installment. None of those can enter a proposal, and none is Treasury's to settle before the rest may
go in, so the rest goes in and each is listed with its reason and, when it has an AP, a link to it. Only a list that
cannot be read, is empty or too long, or loses a race for an installment is refused whole. Reading the sheet and
keeping all of it or none are `table_import`'s; the rules for an installment to enter a batch are `Installment`'s
(`refused_by_record`, `refused_by_open_batch`).

The exception to leaving a payment out is a posted payment whose installment sits on a line of a draft.
ERP has paid it, so the line leaves the draft and the installment is recorded with the other posted payments, and a list
pasted after ERP posted needs no click on the draft first.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BatchImportResult` | - |
| `Outcome` | What one number of the list became: `kind` is an outcome code, `batch` the proposal when it went into one. |
| `Problem` | One reason a number was not added (a race for an installment, or a list that is empty or too long, has no row). |
| `UploadedNumbers` | What an upload lists, read and not imported: `numbers` is `[(row, number)]`, empty when `errors` say why not. |

| Function | Ringkasan |
| :--- | :--- |
| `import_batch` | Import every payment number of `fileobj` (.xlsx, `TEMPLATE_HEADER` column) as `by`'s batch, or none. |
| `import_pasted` | Import every payment number of `pasted` (see `_tokens`) as `by`'s batch, or none; a row is a line of it. |
| `outcome_text` | The words for an outcome code of `PaymentNumberImportRow`: a placement's, else the problem's message. |
| `read_upload` | The `(row, number)` pairs of `fileobj` (.xlsx, `TEMPLATE_HEADER` column), without importing any. |
| `write_template` | An empty import file: the header row only. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ASKED_NOT_FOUND` | - | - |
| `COLUMN` | - | - |
| `HELD_GONE` | - | - |
| `MAX_ROWS` | - | - |
| `MESSAGES` | - | - |
| `OUTCOME_LABELS` | - | - |
| `SEPARATORS` | - | - |
| `TEMPLATE_HEADER` | - | - |

#### `class account_payable.services.batch_import.BatchImportResult`

```python
class BatchImportResult(errors: list[tuple[int | None, str]] = list(), problems: list[Problem] = list(), recorded: PaymentBatch | None = None, recorded_count: int = 0, draft: PaymentBatch | None = None, drafted: int = 0, tied: int = 0, remainders: int = 0, outcomes: list[Outcome] = list(), run: PaymentNumberImport | None = None)
```

**Bases:** `TableResult`

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `batch` | - | The proposal the list went to, when it went to one place only: the draft, else the recorded proposal. |
| `draft` | `PaymentBatch \| None` | - |
| `drafted` | `int` | - |
| `outcomes` | `list[Outcome]` | - |
| `problems` | `list[Problem]` | - |
| `recorded` | `PaymentBatch \| None` | - |
| `recorded_count` | `int` | - |
| `remainders` | `int` | - |
| `run` | `PaymentNumberImport \| None` | - |
| `tied` | `int` | - |
| `unplaced` | - | The numbers that were not added, each with its reason; the rest of the list went in. |

#### `class account_payable.services.batch_import.Outcome`

```python
class Outcome(row: int, number: str, kind: str, batch: int | None = None)
```

What one number of the list became: `kind` is an outcome code, `batch` the proposal when it went into one.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `batch` | `int \| None` | - |
| `kind` | `str` | - |
| `number` | `str` | - |
| `row` | `int` | - |

#### `class account_payable.services.batch_import.Problem`

```python
class Problem(row: int | None, number: str, code: str, entry: int | None = None, reason: str = '')
```

One reason a number was not added (a race for an installment, or a list that is empty or too long, has no row).

`number` is the payment number the row carries and `entry` the AP its payment belongs to, when it has one.
`reason` is why the sync holds the payment (`HeldErpPayment.reason`) when `code` is 'held'.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | `str` | - |
| `entry` | `int \| None` | - |
| `number` | `str` | - |
| `reason` | `str` | - |
| `row` | `int \| None` | - |

#### `class account_payable.services.batch_import.UploadedNumbers`

```python
class UploadedNumbers(errors: list[tuple[int | None, str]] = list(), numbers: list[tuple[int, str]] = list())
```

**Bases:** `TableResult`

What an upload lists, read and not imported: `numbers` is `[(row, number)]`, empty when `errors` say why not.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `numbers` | `list[tuple[int, str]]` | - |

#### `account_payable.services.batch_import.import_batch`

```python
def account_payable.services.batch_import.import_batch(fileobj, by, *, draft=None, new_note=None) -> BatchImportResult
```

Import every payment number of `fileobj` (.xlsx, `TEMPLATE_HEADER` column) as `by`'s batch, or none.

#### `account_payable.services.batch_import.import_pasted`

```python
def account_payable.services.batch_import.import_pasted(pasted, by, *, draft=None, new_note=None) -> BatchImportResult
```

Import every payment number of `pasted` (see `_tokens`) as `by`'s batch, or none; a row is a line of it.

#### `account_payable.services.batch_import.outcome_text`

```python
def account_payable.services.batch_import.outcome_text(code)
```

The words for an outcome code of `PaymentNumberImportRow`: a placement's, else the problem's message.

#### `account_payable.services.batch_import.read_upload`

```python
def account_payable.services.batch_import.read_upload(fileobj) -> UploadedNumbers
```

The `(row, number)` pairs of `fileobj` (.xlsx, `TEMPLATE_HEADER` column), without importing any.

#### `account_payable.services.batch_import.write_template`

```python
def account_payable.services.batch_import.write_template(destination)
```

An empty import file: the header row only.

### `account_payable.services.benford_analytics`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `BenfordAnalyticsService` | - |

#### `class account_payable.services.benford_analytics.BenfordAnalyticsService`

```python
class BenfordAnalyticsService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `benford_analysis` | - |
| `benford_dashboard` | - |

###### `benford_analysis`

```python
def benford_analysis()
```

###### `benford_dashboard`

```python
def benford_dashboard()
```

### `account_payable.services.btd_ver`

The BTD/VER number inside a Check No: what vendors and other divisions quote when they ask about a payment.

Treasury types the Check No as free text (project code, the BTD/VER number, contract, PO, in that rough
order), so the number is read out of it and nothing is stored: a stored copy could go stale.

#### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `btd_key` | One spelling of a BTD/VER number: sequence without leading zeros, two-digit month, two-digit year (`N/VER/MM/YY`). |
| `btd_keys` | The BTD numbers written in `text`, each BTD once whatever its spelling (`btd_key`), in the order written. The one |
| `btd_ver_numbers` | The BTD/VER numbers written in `text`, upper-cased, each once, in the order written. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BTD_VER` | - | - |
| `MONTH` | - | - |

#### `account_payable.services.btd_ver.btd_key`

```python
def account_payable.services.btd_ver.btd_key(number: str | None) -> str
```

One spelling of a BTD/VER number: sequence without leading zeros, two-digit month, two-digit year (`N/VER/MM/YY`).

The month may be Roman or in digits and the year in two or four, so `0012/ver/VIII/2026` and `12/VER/08/26` are
one number. A text that is not such a number comes back stripped and upper-cased, not refused: whether a BTD
is right is for the reader of the list to see.

DEBT: the list of an AP (`APEntry.btd_vers`) still shows each spelling it finds on its payments as its own line.
The owner of the AP panel deciding to show the folded number there removes it.

#### `account_payable.services.btd_ver.btd_keys`

```python
def account_payable.services.btd_ver.btd_keys(text: str | None) -> list[str]
```

The BTD numbers written in `text`, each BTD once whatever its spelling (`btd_key`), in the order written. The one
reader of the Obligo lists, of the Check No it is compared with and of the AP's SCF mark.

#### `account_payable.services.btd_ver.btd_ver_numbers`

```python
def account_payable.services.btd_ver.btd_ver_numbers(text: str | None) -> list[str]
```

The BTD/VER numbers written in `text`, upper-cased, each once, in the order written.

### `account_payable.services.check_no_dates`

A due date written in a Check No, read when a termin is made and never guessed.

Treasury types the Check No as free text, so a date in it can be anything: when a document was received, a
period, a due date. Only a date that carries the label `Jatuh Tempo` (or `JT Tempo`) and is the one date of the
text is read. A range, a second date, a year left out, or a day and month swapped reads as no date: a wrong
due date on a termin is worse than none, because the forecasts and the batch lines trust it.

No Check No of a live payment of 2026 says "cair", "pencairan" or "SCF", so no disbursement date is read.

#### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `due_date` | The due date `text` states, or None when it states none or more than one date. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ANY_DATE` | - | - |
| `DUE_LABEL` | - | - |

#### `account_payable.services.check_no_dates.due_date`

```python
def account_payable.services.check_no_dates.due_date(text: str | None) -> datetime.date | None
```

The due date `text` states, or None when it states none or more than one date.

### `account_payable.services.commitment_analytics`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CommitmentAnalyticsService` | Payment Commitment Analytics Service |

#### `class account_payable.services.commitment_analytics.CommitmentAnalyticsService`

```python
class CommitmentAnalyticsService
```

Payment Commitment Analytics Service

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `cash_requirement` | Daily cash requirement forecast |
| `commitment_dashboard` | Complete commitment dashboard |
| `get_commitment_date_range` | Installments due in the range, not approved yet, of APs still open in ERP. |
| `monthly_commitment` | Monthly commitment trend |
| `next_month_commitment` | Commitments due next month |
| `next_week_commitment` | Commitments due next week |
| `this_month_commitment` | Commitments due this month |
| `this_week_commitment` | Commitments due this week |
| `today_commitment` | Commitments due today |
| `tomorrow_commitment` | Commitments due tomorrow |
| `weekly_commitment` | Weekly commitment trend |

###### `cash_requirement`

```python
def cash_requirement(days=30)
```

Daily cash requirement forecast

###### `commitment_dashboard`

```python
def commitment_dashboard()
```

Complete commitment dashboard

###### `get_commitment_date_range`

```python
def get_commitment_date_range(start_date, end_date)
```

Installments due in the range, not approved yet, of APs still open in ERP.

###### `monthly_commitment`

```python
def monthly_commitment(months=12)
```

Monthly commitment trend

###### `next_month_commitment`

```python
def next_month_commitment()
```

Commitments due next month

###### `next_week_commitment`

```python
def next_week_commitment()
```

Commitments due next week

###### `this_month_commitment`

```python
def this_month_commitment()
```

Commitments due this month

###### `this_week_commitment`

```python
def this_week_commitment()
```

Commitments due this week

###### `today_commitment`

```python
def today_commitment()
```

Commitments due today

###### `tomorrow_commitment`

```python
def tomorrow_commitment()
```

Commitments due tomorrow

###### `weekly_commitment`

```python
def weekly_commitment(weeks=12)
```

Weekly commitment trend

### `account_payable.services.concentration_analytics`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ConcentrationAnalyticsService` | - |

#### `class account_payable.services.concentration_analytics.ConcentrationAnalyticsService`

```python
class ConcentrationAnalyticsService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `concentration_dashboard` | - |

###### `concentration_dashboard`

```python
def concentration_dashboard()
```

### `account_payable.services.currency_analytics`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CurrencyAnalyticsService` | - |

#### `class account_payable.services.currency_analytics.CurrencyAnalyticsService`

```python
class CurrencyAnalyticsService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `currency_dashboard` | - |
| `currency_distribution` | - |

###### `currency_dashboard`

```python
def currency_dashboard()
```

###### `currency_distribution`

```python
def currency_distribution()
```

### `account_payable.services.data_quality`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `DataQualityService` | Data Quality Analytics Service |

#### `class account_payable.services.data_quality.DataQualityService`

```python
class DataQualityService
```

Data Quality Analytics Service

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `duplicate_payment_number` | Check for duplicate payment numbers |
| `duplicate_rows` | Find duplicate rows based on key fields |
| `invalid_amount` | Check for invalid amounts |
| `invalid_currency` | Check for invalid currencies |
| `invalid_date` | Check for invalid dates |
| `missing_values` | Get detailed missing values analysis |
| `quality_report` | Generate comprehensive quality report |
| `summary` | Get overall data quality summary |

###### `duplicate_payment_number`

```python
def duplicate_payment_number()
```

Check for duplicate payment numbers

###### `duplicate_rows`

```python
def duplicate_rows()
```

Find duplicate rows based on key fields

###### `invalid_amount`

```python
def invalid_amount()
```

Check for invalid amounts

###### `invalid_currency`

```python
def invalid_currency()
```

Check for invalid currencies

###### `invalid_date`

```python
def invalid_date()
```

Check for invalid dates

###### `missing_values`

```python
def missing_values()
```

Get detailed missing values analysis

###### `quality_report`

```python
def quality_report()
```

Generate comprehensive quality report

###### `summary`

```python
def summary()
```

Get overall data quality summary

### `account_payable.services.document_key`

The identity of an LC/SKBDN document, shared by the Excel import and the ERP sync.

Treasury types the number as it reads on the document, and ERP carries it in
free text after the instrument's name, so the two agree only once everything
but letters and digits is dropped.

#### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `document_key` | - |

#### `account_payable.services.document_key.document_key`

```python
def account_payable.services.document_key.document_key(number: str | None) -> str
```

### `account_payable.services.duplicate_analytics`

Pairs of APs that look like the same bill, found when they are read.

Two rules, each a `DuplicatePair.rule`: the same document number, or the same vendor and amount. A pair is
never stored: nothing reviews one yet, and a stored pair goes stale as soon as an AP changes.
`account_payable_duplicatedetection` held them, rebuilt by a button, until migration 0042 dropped it.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `DuplicateAnalyticsService` | - |
| `DuplicatePair` | `entry2` looks like a copy of `entry1`, the oldest AP of its group, by `rule`. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CONFIDENCE` | - | - |
| `SAME_DOCUMENT` | - | - |
| `SAME_VENDOR_AMOUNT` | - | - |

#### `class account_payable.services.duplicate_analytics.DuplicateAnalyticsService`

```python
class DuplicateAnalyticsService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `duplicate_dashboard` | - |
| `pairs` | Every `DuplicatePair`, same-document pairs first; one query. |

###### `duplicate_dashboard`

```python
def duplicate_dashboard()
```

###### `pairs`

```python
def pairs()
```

Every `DuplicatePair`, same-document pairs first; one query.

Only APs with a document number and a vendor are compared. Each group pairs its oldest AP with
each of the others; a pair the document rule already holds is not repeated by the vendor rule.

#### `class account_payable.services.duplicate_analytics.DuplicatePair`

```python
class DuplicatePair
```

**Bases:** `NamedTuple`

`entry2` looks like a copy of `entry1`, the oldest AP of its group, by `rule`.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `confidence` | - | - |
| `entry1` | `int` | - |
| `entry2` | `int` | - |
| `rule` | `str` | - |

### `account_payable.services.erp_partner`

The ERP partners that received a payment: one `ErpPartner` each, made and renamed by the sync.

#### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `clean_partner_name` | The partner name as `ErpPartner` keeps it: trimmed and cut to the column, so one odd value stops no sync. |
| `reconcile` | Bring ``partner`` to the name and tax number ERP gives now, without saving; the fields that changed. |
| `remember` | The `ErpPartner` of ERP partner ``source_id``, made when new, and renamed or given the tax number ERP has now. |

#### `account_payable.services.erp_partner.clean_partner_name`

```python
def account_payable.services.erp_partner.clean_partner_name(name: str | None) -> str
```

The partner name as `ErpPartner` keeps it: trimmed and cut to the column, so one odd value stops no sync.

#### `account_payable.services.erp_partner.reconcile`

```python
def account_payable.services.erp_partner.reconcile(partner: ErpPartner, name: str | None, tax_number: str) -> list[str]
```

Bring ``partner`` to the name and tax number ERP gives now, without saving; the fields that changed.

A blank name never replaces one already kept: a payment whose partner row the read did not return says nothing
about the name. The tax number is replaced as given, blank included, because ERP clearing it is a change.

#### `account_payable.services.erp_partner.remember`

```python
def account_payable.services.erp_partner.remember(source_id: int, name: str | None, tax_number: str) -> ErpPartner
```

The `ErpPartner` of ERP partner ``source_id``, made when new, and renamed or given the tax number ERP has now.

``tax_number`` is `vendor_matching.clean_tax_number` of the partner's NPWP.

### `account_payable.services.executive_kpi`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ExecutiveKPIService` | Executive KPI Analytics Service |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ZERO` | - | - |

#### `class account_payable.services.executive_kpi.ExecutiveKPIService`

```python
class ExecutiveKPIService
```

Executive KPI Analytics Service

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_kpi_dashboard` | Complete KPI dashboard, from two queries whatever the number of APs. |

###### `get_kpi_dashboard`

```python
def get_kpi_dashboard()
```

Complete KPI dashboard, from two queries whatever the number of APs.

One groups the APs by payment status and currency and the rest is summed here; the other counts
the distinct vendors, the one figure that cannot be summed from groups.

### `account_payable.services.executive_narrative`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ExecutiveNarrativeService` | - |

#### `class account_payable.services.executive_narrative.ExecutiveNarrativeService`

```python
class ExecutiveNarrativeService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `generate_narrative` | - |

###### `generate_narrative`

```python
def generate_narrative()
```

### `account_payable.services.facility_usage`

How much of a facility's limit the bank's lists say is used on a day, and what is left of it.

Worked out when a page is drawn and stored nowhere, so an upload, a delete, a limit row or a rule that changes moves the
answer at once. The Facilities page and the Non cash tab both read it here, so a facility answers the same on both.

The documents (SKBDN and guarantees, `FacilityUsageList`) and the BTDs (`ObligoList`) that the bank lists under a facility
use its limit. Each becomes a `Use`, read from every list of the facility dated no later than the day (the lists the newer
ones replaced too, which `BankSnapshot.standing_on` leaves out: a rule that never gives a repaid part back needs the documents
that are no longer listed). The rule on the limit row in force (`FacilityLimit.restoration`) says which `Use`s still hold
a part of the limit (`RESTORATION`). An empty rule is no rule: nothing is worked out, since each of the three answers
differently and a default would be shown as the bank's answer.

DEBT: a document or BTD that is in no upload is not known, one that a list leaves out and a later list holds again is read as
never gone, and the repayment day the bank writes is believed, since the lists are the only source. The bank keeping a
cumulative sheet of repayments removes it.
DEBT: `when_all_repaid` leaves out the "before it falls due" condition of the Treasury note on BTN, so a repayment after the
due day gives the limit back too. Treasury saying whether the condition holds, and then `Use` carrying the due day, removes it.
DEBT: `never` counts from the first document of the facility, since no file says when the contract started, so a new contract
leaves the old documents counted. Treasury giving the start of a contract, read as the date of its first limit row, removes it.
DEBT: a document counts whole until its last stage is repaid and one with no stage counts while it is listed, past its own
expiry too; a BTD of a sheet headed "belum jalan" or "pengajuan baru" counts when its Tagihan is filled. Treasury or the Biro
Fasilitas Bank saying when a document stops using the limit, and what those two headings mean, removes it.
DEBT: a document or BTD with no issue day is taken as there from the start, so under `when_all_repaid` one of them keeps every
repaid part counted, and a day later than the list that holds it is believed. The bank sheets giving the day, or Treasury
saying how an empty day is read, removes it.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Total` | The facilities of one currency added up: `used` and `remaining` of those that are worked out, and how many of the |
| `Use` | One document or BTD that the bank lists under a facility. |
| `Used` | What a facility has used on a day: `amount`, or None with the `reason` it is not worked out, and how many of the |
| `Utilization` | The limit row in force for a facility and what is used of it: what a page draws of one facility. |

| Function | Ringkasan |
| :--- | :--- |
| `total` | The `Total` of `utilizations`, one for each facility of one currency. |
| `used` | The `Used` of a facility on `day` under the rule `restoration`, from its `uses` (those the lists dated no later than |
| `used_by_facility` | `{facility id: Utilization}` on `day` for the facilities that have a limit in force on it, `rows` being the |
| `without_facility` | `{kind of list: how many}` of the bank lists dated no later than `day` that name no facility, for the kinds that have |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `NO_AMOUNT` | - | - |
| `NO_LISTS` | - | - |
| `NO_RULE` | - | - |
| `RESTORATION` | - | - |
| `WHY` | - | - |
| `ZERO` | - | - |

#### `class account_payable.services.facility_usage.Total`

```python
class Total
```

**Bases:** `NamedTuple`

The facilities of one currency added up: `used` and `remaining` of those that are worked out, and how many of the
`facilities` those are (`counted`). Both are None when none is.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `counted` | `int` | - |
| `facilities` | `int` | - |
| `remaining` | `Decimal \| None` | - |
| `used` | `Decimal \| None` | - |

#### `class account_payable.services.facility_usage.Use`

```python
class Use
```

**Bases:** `NamedTuple`

One document or BTD that the bank lists under a facility.

`since` is the day it was issued or disbursed (None: it was there from the start) and `until` the day it was repaid
(None: it is not repaid). `amount` is None when the list leaves it empty.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | `Decimal \| None` | - |
| `since` | `object` | - |
| `until` | `object` | - |

#### `class account_payable.services.facility_usage.Used`

```python
class Used
```

**Bases:** `NamedTuple`

What a facility has used on a day: `amount`, or None with the `reason` it is not worked out, and how many of the
`Use`s that hold the limit have no amount, so are not in it. `as_of` is the day of the newest list that was read, None
where it is not known (`used` reads no list).

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | `Decimal \| None` | - |
| `as_of` | `object` | - |
| `reason` | `str` | - |
| `uncounted` | `int` | - |
| `uncounted_why` | - | - |
| `why` | - | `reason` as a sentence, and '' for a facility that has an amount. |

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `remaining` | What is left of `limit` (the amount of the row in force), negative when the bank lists more than the limit, |

###### `remaining`

```python
def remaining(limit)
```

What is left of `limit` (the amount of the row in force), negative when the bank lists more than the limit,
and None while `amount` is not worked out.

#### `class account_payable.services.facility_usage.Utilization`

```python
class Utilization
```

**Bases:** `NamedTuple`

The limit row in force for a facility and what is used of it: what a page draws of one facility.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `facility` | - | - |
| `remaining` | - | What is left of the limit, as `Used.remaining` says. |
| `row` | `object` | - |
| `used` | `Used` | - |

#### `account_payable.services.facility_usage.total`

```python
def account_payable.services.facility_usage.total(utilizations)
```

The `Total` of `utilizations`, one for each facility of one currency.

#### `account_payable.services.facility_usage.used`

```python
def account_payable.services.facility_usage.used(uses, restoration, day)
```

The `Used` of a facility on `day` under the rule `restoration`, from its `uses` (those the lists dated no later than
`day` give). Reads nothing: the database is read by `used_by_facility`.

#### `account_payable.services.facility_usage.used_by_facility`

```python
def account_payable.services.facility_usage.used_by_facility(rows, day)
```

`{facility id: Utilization}` on `day` for the facilities that have a limit in force on it, `rows` being the
`FacilityLimit` rows, newest first, of which `FacilityLimit.standing_in` picks those.

One query for each kind of list however many facilities there are: the lines of all of them are read together.

#### `account_payable.services.facility_usage.without_facility`

```python
def account_payable.services.facility_usage.without_facility(day)
```

`{kind of list: how many}` of the bank lists dated no later than `day` that name no facility, for the kinds that have
any. They take nothing from the limit of any facility.

### `account_payable.services.facility_usage_check`

Does a document of the bank's recap have its AP, and does ERP bear out what the bank says of its UPAS?

Read when the page is drawn and stored nowhere, so an AP that is typed, corrected or marked opened, a debit the sync
reads, or a recap that is replaced or deleted changes the answer at once, as `obligo_check` does for an Obligo line. A
fact, never that the bank is wrong: the AP may only not have been typed yet, and ERP may only not have the voucher.

Two comparisons, the first for every document and the second for SKBDN and LC only, since the sync reads a debit only
for those two instruments (`ap_entry_transform`) and a guarantee has none in ERP:

- against the APs of the register, by the document's number as `document_key` folds it, never by a prefix: the number
  is read whole because an SKBDN of another bank may not start as the sampled ones do. Only about 16% of the vouchers
  that name an SKBDN carry a number at all, so nothing here reads a number out of a voucher text; a debit reaches a
  document through the AP the sync filed it under, by `ErpPayment.kind`;
- against the debits ERP holds for that number: `ErpPayment` of the kind `DEBIT` under the APs that carry it. Only
  whether there is one is compared, not how many for each stage (not every stage has one debit, and three of 13 sampled
  numbers had more than one).

Whether "ERP holds no debit" means the stage is not repaid there is not known: a voucher with no number cannot be joined
to a document, and the sync holds back a debit whose number it cannot read, so the sentence says only what is not there.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Finding` | - |

| Function | Ringkasan |
| :--- | :--- |
| `attach` | `documents` (which come with what `check` reads) as a list, each given its `findings`: the one way every reader of |
| `check` | `{document pk: tuple of Finding}` for `documents`, which come with `instrument`, `vendor`, `project` and `stages` |
| `reading` | `documents` (a queryset of `FacilityUsageDocument`) with what `check` reads, what every reader asks for at least. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CANDIDATES_NAMED` | - | - |
| `DEBITED_RUNNING` | - | - |
| `EXPIRY_DIFFERS` | - | - |
| `NOT_OPENED` | - | - |
| `NO_AP` | - | - |
| `NO_DEBIT` | - | - |
| `NUMBER_DIFFERS` | - | - |
| `ONLY_FROM_ERP` | - | - |
| `OTHER_VENDOR_OR_PROJECT` | - | - |
| `RESULTS` | - | - |
| `WHY` | - | - |

#### `class account_payable.services.facility_usage_check.Finding`

```python
class Finding
```

**Bases:** `NamedTuple`

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `document` | `object` | - |
| `facts` | `dict` | - |
| `result` | `str` | - |
| `why` | - | `result` as a sentence, the one every reader shows. |

#### `account_payable.services.facility_usage_check.attach`

```python
def account_payable.services.facility_usage_check.attach(documents)
```

`documents` (which come with what `check` reads) as a list, each given its `findings`: the one way every reader of
the recap finds what is odd about them.

#### `account_payable.services.facility_usage_check.check`

```python
def account_payable.services.facility_usage_check.check(documents)
```

`{document pk: tuple of Finding}` for `documents`, which come with `instrument`, `vendor`, `project` and `stages`
read. A few queries however many documents there are: the LC/SKBDN register read once, and the debits counted per AP.

#### `account_payable.services.facility_usage_check.reading`

```python
def account_payable.services.facility_usage_check.reading(documents)
```

`documents` (a queryset of `FacilityUsageDocument`) with what `check` reads, what every reader asks for at least.

### `account_payable.services.facility_usage_import`

The recap of SKBDN and bank guarantees from the Biro Fasilitas Bank, read from a `.xlsx` and saved whole or not at all.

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

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `DocumentRead` | A document as its rows say it: the cells of its block, the stages of every row of it, and where it first stands. |
| `RecapResult` | What `import_recap` did: the list it wrote (None when it wrote nothing), the counts, and what it did not read. |
| `StageRead` | - |

| Function | Ringkasan |
| :--- | :--- |
| `import_recap` | Read the `.xlsx` `source` and save it as the recap of `facility` as of `as_of` (a day that is not after today); |
| `save` | The list of `facility` as of `as_of` with `documents` (`DocumentRead`s), or nothing: a document whose project is not |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `COLUMNS` | - | - |
| `COUNTED` | - | - |
| `DOCUMENT_FIELDS` | - | - |
| `EMPTY_COST` | - | - |
| `FILL_DOWN` | - | - |
| `GUARANTEES` | - | - |
| `HEADINGS` | - | - |
| `LONGEST_NAME` | - | - |
| `LONGEST_NUMBER` | - | - |
| `LONGEST_PRODUCT` | - | - |
| `LONGEST_STATUS` | - | - |
| `RUPIAH` | - | - |
| `SHAPES` | - | - |

#### `class account_payable.services.facility_usage_import.DocumentRead`

```python
class DocumentRead(number: str, product: str, beneficiary: str, project_code: str, amount: Decimal | None, issued_on: datetime.date | None, expires_on: datetime.date | None, note: str, upas_status: str, where: tuple, stages: list = list())
```

A document as its rows say it: the cells of its block, the stages of every row of it, and where it first stands.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `SAME` | - | - |
| `amount` | `Decimal \| None` | - |
| `beneficiary` | `str` | - |
| `expires_on` | `datetime.date \| None` | - |
| `issued_on` | `datetime.date \| None` | - |
| `key` | - | - |
| `note` | `str` | - |
| `number` | `str` | - |
| `product` | `str` | - |
| `project_code` | `str` | - |
| `stages` | `list` | - |
| `upas_status` | `str` | - |
| `where` | `tuple` | - |

#### `class account_payable.services.facility_usage_import.RecapResult`

```python
class RecapResult(errors: list[tuple[int | None, str]] = list(), usage_list: FacilityUsageList | None = None, documents: int = 0, stages: int = 0, skipped_sheets: list = list(), unread: dict = dict())
```

**Bases:** `TableResult`

What `import_recap` did: the list it wrote (None when it wrote nothing), the counts, and what it did not read.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `documents` | `int` | - |
| `skipped_sheets` | `list` | - |
| `stages` | `int` | - |
| `unread` | `dict` | - |
| `usage_list` | `FacilityUsageList \| None` | - |

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `sentence` | The saved list in words, with what was not read in numbers. |

###### `sentence`

```python
def sentence()
```

The saved list in words, with what was not read in numbers.

#### `class account_payable.services.facility_usage_import.StageRead`

```python
class StageRead(started_on: datetime.date, due_on: datetime.date, settled_on: datetime.date | None, estimated_cost: Decimal | None, actual_cost: Decimal | None, settlement_amount: Decimal | None, document_status: str)
```

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_cost` | `Decimal \| None` | - |
| `document_status` | `str` | - |
| `due_on` | `datetime.date` | - |
| `estimated_cost` | `Decimal \| None` | - |
| `settled_on` | `datetime.date \| None` | - |
| `settlement_amount` | `Decimal \| None` | - |
| `started_on` | `datetime.date` | - |

#### `account_payable.services.facility_usage_import.import_recap`

```python
def account_payable.services.facility_usage_import.import_recap(source, facility, as_of, user) -> RecapResult
```

Read the `.xlsx` `source` and save it as the recap of `facility` as of `as_of` (a day that is not after today);
returns what happened, `result.errors` holding `(Excel row or None, why)` for each problem, and nothing is saved then.

#### `account_payable.services.facility_usage_import.save`

```python
def account_payable.services.facility_usage_import.save(facility, as_of, documents, user, result)
```

The list of `facility` as of `as_of` with `documents` (`DocumentRead`s), or nothing: a document whose project is not
known, or whose beneficiary no vendor can be made of, goes into `result.errors` and rolls the whole list back, the
vendors made for the documents before it included.

### `account_payable.services.forecast_analytics`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ForecastAnalyticsService` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `SUMS_PER_QUERY` | - | - |

#### `class account_payable.services.forecast_analytics.ForecastAnalyticsService`

```python
class ForecastAnalyticsService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `monthly_forecast` | - |
| `weekly_forecast` | - |

###### `monthly_forecast`

```python
def monthly_forecast(periods=12)
```

###### `weekly_forecast`

```python
def weekly_forecast(periods=12)
```

### `account_payable.services.instrument_import`

LC and SKBDN payables from treasury's Excel file.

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

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ImportResult` | - |

| Function | Ringkasan |
| :--- | :--- |
| `add_payable` | Create one payable from the Add AP form; returns `(column, message)` errors (empty when created). |
| `edit_payable` | `by` changes AP `pk` from the Edit AP form; returns `(column, message)` errors (empty when saved). |
| `free_installment` | What `_free_installment` finds for `entry`: the installment its due date field moves, if any. |
| `import_instruments` | Import every row of `fileobj` (.xlsx, `TEMPLATE_HEADER` columns), or none. |
| `mark_opened` | `by` records that the bank opened LC or SKBDN `pk`, with the terms it holds; returns `(column, message)` errors. |
| `unmark_opened` | `by` takes back that the bank opened `pk`: the terms go and the document is outstanding again. |
| `write_template` | An empty import file: the header row only. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DECIDED_FIELDS` | - | - |
| `OPTIONAL_HEADER` | - | - |
| `REQUIRED` | - | - |
| `TEMPLATE_HEADER` | - | - |
| `TREASURY_HEADERS` | - | - |

#### `class account_payable.services.instrument_import.ImportResult`

```python
class ImportResult(errors: list[tuple[int | None, str]] = list(), created: int = 0, updated: int = 0, unchanged: int = 0)
```

**Bases:** `TableResult`

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created` | `int` | - |
| `unchanged` | `int` | - |
| `updated` | `int` | - |

#### `account_payable.services.instrument_import.add_payable`

```python
def account_payable.services.instrument_import.add_payable(values) -> list[tuple[str | None, str]]
```

Create one payable from the Add AP form; returns `(column, message)` errors (empty when created).

Same rules as an import row (`TEMPLATE_HEADER` keys). A document that already
exists is an error here: a form must not silently overwrite a payable.

#### `account_payable.services.instrument_import.edit_payable`

```python
def account_payable.services.instrument_import.edit_payable(by, pk, values) -> list[tuple[str | None, str]]
```

`by` changes AP `pk` from the Edit AP form; returns `(column, message)` errors (empty when saved).

Same rules as an import row (`TEMPLATE_HEADER` keys), and all or nothing like `add_payable`.

#### `account_payable.services.instrument_import.free_installment`

```python
def account_payable.services.instrument_import.free_installment(entry)
```

What `_free_installment` finds for `entry`: the installment its due date field moves, if any.

#### `account_payable.services.instrument_import.import_instruments`

```python
def account_payable.services.instrument_import.import_instruments(fileobj) -> ImportResult
```

Import every row of `fileobj` (.xlsx, `TEMPLATE_HEADER` columns), or none.

#### `account_payable.services.instrument_import.mark_opened`

```python
def account_payable.services.instrument_import.mark_opened(by, pk, values) -> list[tuple[str | None, str]]
```

`by` records that the bank opened LC or SKBDN `pk`, with the terms it holds; returns `(column, message)` errors.

The same call changes the terms of one already opened. All three may be empty: the row is what says it is opened
(`InstrumentTerms`), so an LC the bank opened without a word on collateral or expiry still leaves the outstanding
list. Only a payable added here, as the register lists them.

#### `account_payable.services.instrument_import.unmark_opened`

```python
def account_payable.services.instrument_import.unmark_opened(by, pk) -> None
```

`by` takes back that the bank opened `pk`: the terms go and the document is outstanding again.

#### `account_payable.services.instrument_import.write_template`

```python
def account_payable.services.instrument_import.write_template(destination)
```

An empty import file: the header row only.

### `account_payable.services.obligo_check`

Does the BTD of an Obligo line appear on a payment, and on a payment of the same vendor?

Read when the page is drawn and stored nowhere, so a payment ERP gains or a vendor that is merged changes the answer
at once. A payment that is dead still counts, as in `APEntry.btd_vers`: its document is the one people ask about.
A line that names no vendor has none to compare, so it is only ever missing. What it leaves empty (`ObligoLine.gaps`)
is worded here too, since the readers that ask what is odd about a line ask both.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Verdict` | - |

| Function | Ringkasan |
| :--- | :--- |
| `attach` | `lines` (which come with `btd`) as a list, each given its `verdict`: the one way every reader of the lists |
| `check` | `{line pk: Verdict}` for `lines`, which come with `btd` read. |
| `payments_carrying` | `(check_no, *fields)` of the payments whose Check No may carry one of the BTD `keys` (folded numbers). |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CHUNK` | - | - |
| `GAP_WHY` | - | - |
| `MISSING` | - | - |
| `OTHER_VENDOR` | - | - |
| `PROBLEMS` | - | - |

#### `class account_payable.services.obligo_check.Verdict`

```python
class Verdict
```

**Bases:** `NamedTuple`

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `found` | `bool` | - |
| `gaps` | `tuple` | - |
| `gaps_why` | - | `gaps` as sentences, and '' for a line that leaves none empty. |
| `names_vendor` | - | The line says whose it is; one that does not has no vendor to compare with the payments'. |
| `odd` | - | Whether the line is for someone to look at: the payments say something is wrong, or a cell is empty. |
| `payees` | `tuple` | - |
| `problem` | - | What the payments say is odd about the line, the one rule for every reader: `MISSING` when no payment |
| `vendor_matches` | `bool` | - |
| `why` | - | `problem` as a sentence, the one every reader shows, and '' for a line with none. A fact: the payment may |

#### `account_payable.services.obligo_check.attach`

```python
def account_payable.services.obligo_check.attach(lines)
```

`lines` (which come with `btd`) as a list, each given its `verdict`: the one way every reader of the lists
finds what is odd about them.

#### `account_payable.services.obligo_check.check`

```python
def account_payable.services.obligo_check.check(lines)
```

`{line pk: Verdict}` for `lines`, which come with `btd` read.

#### `account_payable.services.obligo_check.payments_carrying`

```python
def account_payable.services.obligo_check.payments_carrying(keys, *fields)
```

`(check_no, *fields)` of the payments whose Check No may carry one of the BTD `keys` (folded numbers).

One query per `CHUNK` distinct sequence numbers. The query only narrows to the Check No texts that hold
`<sequence>/VER/`; whether one of them holds the very number is for the caller to decide, on the folded spelling.

### `account_payable.services.obligo_import`

A pasted Obligo sheet: read line by line, then saved whole or not at all.

The newest list of a facility stands (`ObligoList.standing_on`), so a list saved without the lines that could not be
read would hide them from whoever reads the facility; one unreadable line therefore saves nothing.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Carried` | The cells of a line of the list that is replaced, which a new line of the same BTD takes where it leaves them empty. |
| `Line` | The cells of one line of a list as `read_row` reads them. |
| `Pasted` | What `parse` read: the lines, the problems with their sheet lines, and `{heading: filled cells not read}`. |

| Function | Ringkasan |
| :--- | :--- |
| `carried_cells` | `{BTD pk: Carried}` of the list that `as_of` replaces for `facility`, the cells its |
| `correct` | Write `row` (what `read_row` read) over `line`: '' once saved, else why not. An empty name takes the vendor off. |
| `parse` | The lines of a pasted sheet: `Pasted(rows, problems, unread)`; `rows` is |
| `read_row` | The cells of one line (a mapping of `name`, `btd`, `due_date`, `disbursed_on` and `amount`, any of them missing) |
| `save` | The list of `facility` as of `as_of` with the lines `parse` read, or nothing: a line whose name no vendor can |
| `vendor_named` | The vendor `name` stands for, made when it names none; `known` keeps one look-up for each name of a sheet. |
| `vendor_of` | `(vendor, why not)` for the name of a line: no name is no vendor and no problem, a name no vendor can be made of |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `HEADING` | - | - |
| `LABELS` | - | - |
| `LONGEST` | - | - |
| `NO_VENDOR` | - | - |
| `POSITIONAL` | - | - |
| `SHEET_TITLES` | - | - |

#### `class account_payable.services.obligo_import.Carried`

```python
class Carried
```

**Bases:** `NamedTuple`

The cells of a line of the list that is replaced, which a new line of the same BTD takes where it leaves them empty.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | `object` | - |
| `disbursed_on` | `object` | - |
| `due_date` | `object` | - |
| `vendor_id` | `object` | - |

#### `class account_payable.services.obligo_import.Line`

```python
class Line
```

**Bases:** `NamedTuple`

The cells of one line of a list as `read_row` reads them.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | `object` | - |
| `btd` | `str` | - |
| `disbursed_on` | `object` | - |
| `due_date` | `object` | - |
| `name` | `str` | - |

#### `class account_payable.services.obligo_import.Pasted`

```python
class Pasted
```

**Bases:** `NamedTuple`

What `parse` read: the lines, the problems with their sheet lines, and `{heading: filled cells not read}`.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `problems` | `list` | - |
| `rows` | `list` | - |
| `unread` | `dict` | - |

#### `account_payable.services.obligo_import.carried_cells`

```python
def account_payable.services.obligo_import.carried_cells(facility, as_of)
```

`{BTD pk: Carried}` of the list that `as_of` replaces for `facility`, the cells its
lines have filled in. A paste of BTDs alone is a new list, and the list that stands would otherwise lose what was
typed on the old one.

#### `account_payable.services.obligo_import.correct`

```python
def account_payable.services.obligo_import.correct(line, row)
```

Write `row` (what `read_row` read) over `line`: '' once saved, else why not. An empty name takes the vendor off.

#### `account_payable.services.obligo_import.parse`

```python
def account_payable.services.obligo_import.parse(text)
```

The lines of a pasted sheet: `Pasted(rows, problems, unread)`; `rows` is
`[(sheet line, Line)]` and `problems` is `[(sheet line, why not)]`.

Columns are separated by tabs, as Excel copies them. Under a heading that names its columns (`Benef`, `Tanggal
Pencairan`, `No BTD` and the amounts after them; or `NAMA SUBKON`, `BTD`, `TAGIHAN`) each cell is read as its
column says. A name left empty is the name of the line above, as the cell of a merged range reads; a filled cell
under a column that has no place on a line (the amounts other than `TAGIHAN`) is not read, and `unread` counts
them by heading. A line
that is only the title of a sheet (`BELUM JALAN`, `PENGAJUAN BARU`) is skipped.

With no such heading, two or three cells are the vendor name, the BTD and the due date, in that order: a sheet of
the bank, whose BTD may be written wrongly, so a cell with no BTD number in it is kept as typed and the readers of
the list show that no payment carries it. One cell is the BTD alone, and more than three are a sheet of other
references with the BTD among them: there the line is only a BTD where it holds a number, so one with none is a
problem and the list does not quietly lack it. Wherever a BTD cell holds several numbers each BTD is a line of the
list, with the vendor and the dates of the line; one written twice in other spellings is still one BTD (`btd_key`).
A line whose second cell reads BTD is a heading, and so is a first line that has the word and no number; a blank
line is skipped.

#### `account_payable.services.obligo_import.read_row`

```python
def account_payable.services.obligo_import.read_row(cells)
```

The cells of one line (a mapping of `name`, `btd`, `due_date`, `disbursed_on` and `amount`, any of them missing)
as `(Line, '')`, else `(None, why not)`. Only the BTD must
be there: the name, the dates and the Tagihan are what whoever pasted may not know. A cell with no BTD number in it
is kept as typed, for the readers of the list to see that no payment carries it.

#### `account_payable.services.obligo_import.save`

```python
def account_payable.services.obligo_import.save(facility, as_of, rows, user, result)
```

The list of `facility` as of `as_of` with the lines `parse` read, or nothing: a line whose name no vendor can
be made of goes into `result.errors` and rolls the whole list back, vendors made for the lines before it included.
A line with no name has no vendor; a cell it leaves empty is taken from the line of the same BTD in the list this
one replaces (`carried_cells`).

#### `account_payable.services.obligo_import.vendor_named`

```python
def account_payable.services.obligo_import.vendor_named(name, known)
```

The vendor `name` stands for, made when it names none; `known` keeps one look-up for each name of a sheet.

#### `account_payable.services.obligo_import.vendor_of`

```python
def account_payable.services.obligo_import.vendor_of(name, known)
```

`(vendor, why not)` for the name of a line: no name is no vendor and no problem, a name no vendor can be made of
is the problem.

### `account_payable.services.recommendation_engine`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `RecommendationEngineService` | - |

#### `class account_payable.services.recommendation_engine.RecommendationEngineService`

```python
class RecommendationEngineService
```

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `generate_recommendations` | - |

###### `generate_recommendations`

```python
def generate_recommendations()
```

### `account_payable.services.request_numbers`

Whole numbers read from request text (a page number, an id), shared by the pages that take them from an address.

#### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `whole_number` | `text` as an int when it is 1 to `MAX_NUMBER_DIGITS` ASCII digits, else None. |
| `whole_numbers` | The comma-separated parts of `text` (a list of ids in one field) as a set of ints; None stands in for a part that is no number. Blank parts are skipped. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `MAX_NUMBER_DIGITS` | - | - |

#### `account_payable.services.request_numbers.whole_number`

```python
def account_payable.services.request_numbers.whole_number(text)
```

`text` as an int when it is 1 to `MAX_NUMBER_DIGITS` ASCII digits, else None.

`str.isdigit` alone also accepts '²' and the digits of other scripts, which `int` then refuses.

#### `account_payable.services.request_numbers.whole_numbers`

```python
def account_payable.services.request_numbers.whole_numbers(text)
```

The comma-separated parts of `text` (a list of ids in one field) as a set of ints; None stands in for a part that is no number. Blank parts are skipped.

### `account_payable.services.risk_analytics`

Risk score of each AP, computed when it is read.

The score rests on the AP's age, which grows every day, so a stored score is stale by the next morning.
`account_payable_riskanalysis` held one until migration 0042 dropped it.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Risk` | The score of one AP and the parts it is made of, each from 0 to 1. |
| `RiskAnalyticsService` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `LEVELS` | - | - |

#### `class account_payable.services.risk_analytics.Risk`

```python
class Risk
```

**Bases:** `NamedTuple`

The score of one AP and the parts it is made of, each from 0 to 1.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `age_days` | `int` | - |
| `amount_score` | `float` | - |
| `currency_score` | `float` | - |
| `document_score` | `float` | - |
| `entry` | `APEntry` | - |
| `overdue_score` | `float` | - |
| `risk_level` | `str` | - |
| `risk_score` | `float` | - |
| `vendor_score` | `float` | - |

#### `class account_payable.services.risk_analytics.RiskAnalyticsService`

```python
class RiskAnalyticsService
```

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BANK_RISK_COEFFICIENT` | - | - |
| `LEVELS` | - | - |

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `assess` | `Risk` of one AP with an amount; None without one. |
| `assess_all` | `Risk` of every AP of `entries` (default: every AP with an amount), highest score first. |
| `entries` | The APs that can be scored (those with an amount), loaded with what `assess` reads. |
| `is_bank_vendor` | - |
| `level_counts` | `{level: APs}` of `risks`, every level present. |

###### `assess`

```python
def assess(entry, today=None)
```

`Risk` of one AP with an amount; None without one.

###### `assess_all`

```python
def assess_all(entries=None, today=None)
```

`Risk` of every AP of `entries` (default: every AP with an amount), highest score first.

APs of one score go oldest first, whatever order `entries` came in: without an ORDER BY PostgreSQL hands rows
back in whatever order they lie, and a page break among equal scores would move from request to request.

###### `entries`

```python
def entries()
```

The APs that can be scored (those with an amount), loaded with what `assess` reads.

###### `is_bank_vendor`

```python
def is_bank_vendor(name)
```

###### `level_counts`

```python
def level_counts(risks)
```

`{level: APs}` of `risks`, every level present.

### `account_payable.services.scf`

Is an AP paid with supply chain finance: does a BTD/VER number on one of its payments stand on a line of an Obligo list?

Read when the AP list or the approval matrix draws (`annotate`), for the APs it draws, and stored nowhere: a list pasted
or a line deleted changes the answer at once, and `Btd` is already the one table the lists point at. A payment that is
dead counts as in `APEntry.btd_vers`.

This reads every line of every list, the replaced lists too, where `ObligoList.standing_on` (what Needs attention and the
Obligo page read) is the list that stands for each facility.

DEBT: which lists decide SCF is written, with no decision from Treasury behind it. Replaced lists count on the guess that a
payment settled since drops off the newer lists and was financed all the same. Treasury saying whether an older list still
decides SCF removes it.
DEBT: the split of the aging by SCF is not built. It needs this rule over every AP (about 20,000 in prod); `among` with no
APs named reads it for all of them, and the aging reading it removes this.
DEBT: every Obligo list is read as a list of SCF payments and its facility is ignored, so a payment financed under a
facility whose list was never pasted reads as not SCF. Treasury saying what the lists stand for removes it.

Also marked where it stands: who may see the mark (`annotate`).

#### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `among` | The pks of the APs that are SCF, as a set: of `entry_ids` when named, of every AP when not. The filter by SCF reads it, |
| `annotate` | Set `is_scf` on each of `entries`: what `marks` says of its pk, None for an AP it says nothing of. The AP list |
| `marks` | `{AP pk: True or False}` for the APs of `entry_ids` that have a BTD/VER number on a payment: True when one of |
| `would_lose` | `(by_line, by_list)`: two `Counter`s (a pk that costs no AP reads 0) of how many APs stop being marked SCF if that |

#### `account_payable.services.scf.among`

```python
def account_payable.services.scf.among(entry_ids=None)
```

The pks of the APs that are SCF, as a set: of `entry_ids` when named, of every AP when not. The filter by SCF reads it,
so "not SCF" is every AP that is not in it, and with no Obligo list at all that is every AP.

Named, it is what `marks` says True of. Unnamed, it cannot go through `marks`, which reads the payments of the APs it is
given (all of them, on 60,000 payments), so it goes the other way: from the numbers the lines of the lists carry to the
payments whose Check No may hold one (`payments_carrying`, the reader the Obligo page's check uses), and keeps the APs
of those that really do. The two give the same set (`test_obligo` holds that). The answer is kept by `list_memory` under
the lines it was read from, and forgotten when a line or a payment is saved (a payment the sync purges forgets through the sync); a payment text typed after the sync waits `list_memory.TTL`.

DEBT: read cold it takes about 2 s on SQLite with 60,000 payments and 127 lines, and its cost on Postgres at prod size
(about the same count) is unmeasured; a Server-Timing reading of the AP list under `?scf=scf` on staging removes it, or
the trigram index noted in `payments_carrying` if it dominates.
DEBT: the dialog that adds APs to a proposal (`_batch_rows.html`) does not draw the mark; passing its rows through
`annotate` and one line of its template removes it.

#### `account_payable.services.scf.annotate`

```python
def account_payable.services.scf.annotate(entries)
```

Set `is_scf` on each of `entries`: what `marks` says of its pk, None for an AP it says nothing of. The AP list
passes the APs of its page, the approval matrix those of the lines it draws, and its PDF all of them.

DEBT: the AP details window and the AP panel (`ap_entry_detail.html`, `_ap_entry_facts.html`) draw the numbers of an AP
without passing it through this function, so the mark stands in the list, the proposals and the PDF but not there. Calling
it in the views of those two removes it.
DEBT: the mark is drawn for everyone who reads those pages, with no `rbac.FACILITY` level asked, so a reader who cannot
open the Obligo page sees which AP is on a list. Nobody has said who may see it; the answer removes it.
DEBT: no test holds that the AP list, the matrix and its PDF draw the mark; `test_obligo` reads only the value the list
gets. Not written: it has not been compared with the weakest keeper (`/seleksi-tes` section 7). Writing a test that
renders a proposal with an AP on an Obligo list and reads the mark off the three, and running that comparison, removes
it.

#### `account_payable.services.scf.marks`

```python
def account_payable.services.scf.marks(entry_ids)
```

`{AP pk: True or False}` for the APs of `entry_ids` that have a BTD/VER number on a payment: True when one of
those numbers is on a line of an Obligo list, False when none is.

An AP with no number is not in it, since nothing says either way, and nothing is said at all while no Obligo list
has a line, or every AP would read as not financed before the first list is pasted.

#### `account_payable.services.scf.would_lose`

```python
def account_payable.services.scf.would_lose()
```

`(by_line, by_list)`: two `Counter`s (a pk that costs no AP reads 0) of how many APs stop being marked SCF if that
one line, or that one list with all its lines, is deleted. An AP loses the mark when every line that carries one of
its BTDs is among the deleted ones. Reads the lines the way `marks` does, every line of every list.

### `account_payable.services.table_import`

What every Excel import of this app does the same way: read the sheet, number its rows, keep all of it or none.

`instrument_import` (LC/SKBDN payables) and `batch_import` (payment numbers into a batch) differ in what a row
means, not in how a file is read or in how a failure is reported. A row error is `(Excel row, message)`, the row
being None for a problem with the file as a whole.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `TableResult` | - |

| Function | Ringkasan |
| :--- | :--- |
| `all_or_nothing` | A transaction that is rolled back when `result.errors` holds anything by the time the block ends. |
| `read_rows` | `[(Excel row, {column: cell})]` of the non-blank rows below the header; None when the file cannot be used. |
| `text` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `logger` | - | - |

#### `class account_payable.services.table_import.TableResult`

```python
class TableResult(errors: list[tuple[int | None, str]] = list())
```

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `errors` | `list[tuple[int \| None, str]]` | - |
| `ok` | `bool` | - |

#### `account_payable.services.table_import.all_or_nothing`

```python
def account_payable.services.table_import.all_or_nothing(result)
```

A transaction that is rolled back when `result.errors` holds anything by the time the block ends.

#### `account_payable.services.table_import.read_rows`

```python
def account_payable.services.table_import.read_rows(fileobj, header, result, aliases=None, optional=())
```

`[(Excel row, {column: cell})]` of the non-blank rows below the header; None when the file cannot be used.

Row numbers are the sheet's own (the header is row 1), which is what the reader of an error looks for. The
reason a file cannot be used goes into `result.errors`. Columns beyond `header` are ignored.
With `aliases` (another name a file may give a column, to the column's name in `header`) a name is matched ignoring
case. A column of `optional` may be missing from the file; its value is then None.

#### `account_payable.services.table_import.text`

```python
def account_payable.services.table_import.text(value) -> str
```

### `account_payable.services.vendor_analytics`

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `VendorAnalyticsService` | Vendor Analytics Service |

#### `class account_payable.services.vendor_analytics.VendorAnalyticsService`

```python
class VendorAnalyticsService
```

Vendor Analytics Service

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `top_vendor` | Top vendors by total amount |
| `vendor_analytics_dashboard` | Complete vendor analytics dashboard |
| `vendor_average` | Vendor average comparison |
| `vendor_concentration` | Vendor concentration analysis (Pareto) |
| `vendor_frequency` | Vendor frequency distribution |
| `vendor_trend` | Vendor trend over time |

###### `top_vendor`

```python
def top_vendor(limit=20)
```

Top vendors by total amount

###### `vendor_analytics_dashboard`

```python
def vendor_analytics_dashboard()
```

Complete vendor analytics dashboard

###### `vendor_average`

```python
def vendor_average()
```

Vendor average comparison

###### `vendor_concentration`

```python
def vendor_concentration()
```

Vendor concentration analysis (Pareto)

###### `vendor_frequency`

```python
def vendor_frequency()
```

Vendor frequency distribution

###### `vendor_trend`

```python
def vendor_trend(vendor_name, months=12)
```

Vendor trend over time

### `account_payable.services.vendor_lookalikes`

Vendors whose names read alike, for Treasury to say whether they are one vendor (the attention page).

ERP lists one company under names that differ by a letter, a space, a dot or the legal form, and the cockpit cannot edit
ERP, so the only remedy is on this side: Treasury groups the two (`Vendor.group`) or says they are not the same
(`VendorDistinct`). Two vendors with the same tax number are already one (`vendor_matching._join`); this is for the ones
that give none, or give two.

Two names are offered when the words that name them (`vendor_matching.name_parts`: no punctuation, no capitals, no PT or
CV) share `SCORE` of their trigrams (`ship_monitor.textmatch`, spaces left out so "Surya Teknik" and "Suryateknik" are one),
unless they carry other numbers or two different legal forms, since "PT Maju" and "CV Maju" can be two companies. Every
pair of names is a comparison, and the pairs grow with the square of the number of vendors, so the trigrams that rule a
pair out are not compared: a pair that reaches `SCORE` must share one of the rarest trigrams of each (prefix filtering),
and only those pairs are scored. The bounds that filtering uses are whole numbers of trigrams, so they are worked out
in integers: a float would put some of them one trigram off. The score is the Dice of the trigrams alone, on purpose not
`textmatch.score` that the fund-source lookalikes read (a containment mix, ranked over a few hundred names, not over
every vendor); a change to `SCORE` or `MIN_LETTERS` gives the kept pairs another digest, so they are found again.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Lookalike` | Two vendors, as `VendorDistinct.pair` orders them, and how alike their names are (exactly, as a fraction). |

| Function | Ringkasan |
| :--- | :--- |
| `find` | `[Lookalike]` among `names`, a list of `(vendor id, name)`, the most alike first. |
| `pairs` | The `Lookalike`s among the vendors that Treasury has not said are two, the most alike first. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CACHE_KEY` | - | - |
| `MIN_LETTERS` | - | - |
| `SCORE` | - | - |

#### `class account_payable.services.vendor_lookalikes.Lookalike`

```python
class Lookalike
```

**Bases:** `NamedTuple`

Two vendors, as `VendorDistinct.pair` orders them, and how alike their names are (exactly, as a fraction).

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `first` | `UUID` | - |
| `score` | `Fraction` | - |
| `second` | `UUID` | - |

#### `account_payable.services.vendor_lookalikes.find`

```python
def account_payable.services.vendor_lookalikes.find(names)
```

`[Lookalike]` among `names`, a list of `(vendor id, name)`, the most alike first.

#### `account_payable.services.vendor_lookalikes.pairs`

```python
def account_payable.services.vendor_lookalikes.pairs()
```

The `Lookalike`s among the vendors that Treasury has not said are two, the most alike first.

### `account_payable.services.vendor_matching`

Vendor dari nama bebas: satu aturan, dipakai ETL AP, jalur CSV import, dan impor LC/SKBDN.

`Vendor` dibuat lazy dari teks -- kalau namanya berpola pihak ketiga
("PT."/"CV.") vendornya dicari, dibuat kalau belum ada; kalau bukan pola itu
(nama orang, transfer internal) tidak dibuat sama sekali dan pemanggil dapat
`None`. Aturan pembedanya sudah diuji empiris -- lihat rencana kerja
`account_payable.etl` -- `supplier_rank`/`customer_rank` ERP tidak layak
dipakai, jadi pola nama tetap satu-satunya sinyal.

A vendor is found by what the caller knows of it, the strongest first: its ERP
partner (`ErpPartner`, tied to the vendor by `VendorSource`), the tax number (NPWP)
that partner gives, then a name it
went by before (`VendorAlias`). Whatever it is found or made by is remembered on
it, so a file naming a vendor ERP brought finds that same vendor. Two ERP partners
that give the same tax number are one legal entity, so they are one vendor: a
vendor already made for each is merged into one (`Vendor.absorb`). The ERP vendor
code is remembered too (`VendorErpCode`) but never searched: a vendor holds
several and one code sits on several vendors.

#### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Entry` | What a caller gives `resolve_vendor` to tell a vendor, as `VendorBook.load` is given it for a whole run. |
| `VendorBook` | What the vendor tables hold for the vendors of a run, in memory while the run decides them one row at a time. |

| Function | Ringkasan |
| :--- | :--- |
| `clean_tax_number` | The first of ``candidates`` that reads as an NPWP, as digits only; empty when none does. |
| `clean_vendor_code` | The ERP vendor code as `VendorErpCode` keeps it: trimmed and cut to the column, so one odd value stops no sync. |
| `counterparty_vendor` | The vendor a counterparty of a document typed in is, made when it is new; None for a name with no letter or digit. |
| `is_vendor_name` | Not a person's name: it carries a legal form (`name_parts`), or is written "A/S", or ends ", BUT". |
| `name_parts` | ``(words, forms)`` of a vendor's name: the words that name it, lower case with no punctuation, and the legal |
| `resolve_vendor` | ``(vendor, would_create)`` untuk ``name``. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `IN_CHUNK` | - | - |
| `WRITE_BATCH` | - | - |
| `logger` | - | - |

#### `class account_payable.services.vendor_matching.Entry`

```python
class Entry
```

**Bases:** `NamedTuple`

What a caller gives `resolve_vendor` to tell a vendor, as `VendorBook.load` is given it for a whole run.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | `str \| None` | - |
| `is_vendor` | `bool \| None` | - |
| `name` | `str \| None` | - |
| `partner_id` | `int \| None` | - |
| `tax_number` | `str \| None` | - |

#### `class account_payable.services.vendor_matching.VendorBook`

```python
class VendorBook(before_merge=None)
```

What the vendor tables hold for the vendors of a run, in memory while the run decides them one row at a time.

`load` reads the partners, sources, aliases and codes the run's rows name in a fixed number of statements;
`resolve` is the rule of `resolve_vendor` over that copy, so a vendor an earlier row made, renamed or merged is
the one a later row finds; `flush` writes the new rows together. `resolve_vendor` is this with one row, so a CSV
import and a sync decide a vendor the same way.

##### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `before_merge` | - | - |

##### Methods

| Method | Ringkasan |
| :--- | :--- |
| `code` | The `VendorErpCode` of ``vendor`` for ``code``, made when none is stored. |
| `flush` | Write what `partner` and `resolve` kept back: renamed partners, then the new vendors, sources and aliases. |
| `load` | Read what the tables hold for ``entries`` (`Entry`), and make the partners they name that are missing. |
| `partner` | The `ErpPartner` of ERP partner ``partner_id`` as ERP gives it now (`erp_partner.remember`), kept for `flush`. |
| `resolve` | ``(vendor, would_create)`` as `resolve_vendor` says it, over the rows `load` read and `resolve` changed. |

###### `code`

```python
def code(vendor, code)
```

The `VendorErpCode` of ``vendor`` for ``code``, made when none is stored.

###### `flush`

```python
def flush()
```

Write what `partner` and `resolve` kept back: renamed partners, then the new vendors, sources and aliases.

###### `load`

```python
def load(entries, create=True)
```

Read what the tables hold for ``entries`` (`Entry`), and make the partners they name that are missing.

``entries`` come in the order the run asks for them: a partner two entries give differently is made from the
first. ``create=False`` writes nothing.

###### `partner`

```python
def partner(partner_id, name, tax_number)
```

The `ErpPartner` of ERP partner ``partner_id`` as ERP gives it now (`erp_partner.remember`), kept for `flush`.

###### `resolve`

```python
def resolve(name, partner_id=None, code=None, create=True, is_vendor=None, tax_number=None, merged=None)
```

``(vendor, would_create)`` as `resolve_vendor` says it, over the rows `load` read and `resolve` changed.

#### `account_payable.services.vendor_matching.clean_tax_number`

```python
def account_payable.services.vendor_matching.clean_tax_number(*candidates: str | None) -> str
```

The first of ``candidates`` that reads as an NPWP, as digits only; empty when none does.

ERP keeps the number in two columns that treasury fills by habit (`res_partner.nomor_npwp`, then `vat`), so
the caller lists them in the order to trust. It reads as an NPWP with 15 or 16 digits that are not all one
digit: a stricter shape than the data shows (none is longer than 16 on 22 Oct 2026) because joining two
vendors on a bad value cannot be undone, while a good one left out costs only a vendor left in two.

#### `account_payable.services.vendor_matching.clean_vendor_code`

```python
def account_payable.services.vendor_matching.clean_vendor_code(code: str | None) -> str
```

The ERP vendor code as `VendorErpCode` keeps it: trimmed and cut to the column, so one odd value stops no sync.

#### `account_payable.services.vendor_matching.counterparty_vendor`

```python
def account_payable.services.vendor_matching.counterparty_vendor(name: str) -> Vendor | None
```

The vendor a counterparty of a document typed in is, made when it is new; None for a name with no letter or digit.

An LC/SKBDN always pays a counterparty, often a foreign one without PT/CV in its name, so a name the PT/CV rule
rejects still becomes a Vendor. For the file of LC/SKBDN and for the Obligo lists.

#### `account_payable.services.vendor_matching.is_vendor_name`

```python
def account_payable.services.vendor_matching.is_vendor_name(name: str | None) -> bool
```

Not a person's name: it carries a legal form (`name_parts`), or is written "A/S", or ends ", BUT".

#### `account_payable.services.vendor_matching.name_parts`

```python
def account_payable.services.vendor_matching.name_parts(name: str | None) -> tuple[str, frozenset[str]]
```

``(words, forms)`` of a vendor's name: the words that name it, lower case with no punctuation, and the legal
forms it wrote (`_FORMS`, `_ENDING_FORMS` last), which are no part of the name itself.

"PT. Maju Jaya" and "Maju  Jaya, PT" give the same words; "PT Maju" and "CV Maju" give the same words and two
forms, since two companies may carry one name under two forms.

#### `account_payable.services.vendor_matching.resolve_vendor`

```python
def account_payable.services.vendor_matching.resolve_vendor(name: str | None, partner_id: int | None = None, code: str | None = None, create: bool = True, is_vendor: bool | None = None, tax_number: str | None = None, merged: list | None = None) -> tuple[Vendor | None, bool]
```

``(vendor, would_create)`` untuk ``name``.

``vendor`` selalu `None` kalau ``name`` bukan pola PT/CV -- itu bukan
kegagalan, melainkan keputusan "bukan vendor pihak ketiga" yang pemanggil
tidak boleh membedakannya dari "gagal dicari".

``partner_id`` (ERP `res_partner.id`), ``code`` (the ERP vendor code) and
``tax_number`` (`clean_tax_number` of the partner's NPWP) come from the sync;
a file gives the name only. The partner finds the vendor, the tax number
finds it for a partner not seen before and joins the vendors of two partners
that give the same one, and the code is only recorded on it. When two
vendors are joined, ``merged`` (if given) gets a ``(merged vendor's pk,
its name, vendor that took its place)`` tuple for each, so a caller that kept
the first can drop it.

``is_vendor`` overrides the name rule when the caller knows better, such as
the payer of an LC/SKBDN debit, whose name may carry no legal form at all.

``create=False`` mencari tanpa menulis -- dipakai ETL saat `--dry-run`.
``would_create`` tetap `True` di jalur itu kalau vendornya belum ada, jadi
pemanggil masih bisa menghitung "akan dibuat" tanpa baris itu sungguh
tertulis.

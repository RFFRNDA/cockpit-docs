# account_payable.services.facility_usage

How much of a facility's limit the bank's lists say is used on a day, and what is left of it.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.facility_usage`

## Remarks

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

## Classes

| Class | Description |
| :--- | :--- |
| [Total](classes/Total/index.md) | The facilities of one currency added up: `used` and `remaining` of those that are worked out, and how many of the`facilities` those are (`counted`). Both are None when none is. |
| [Use](classes/Use/index.md) | One document or BTD that the bank lists under a facility. |
| [Used](classes/Used/index.md) | What a facility has used on a day: `amount`, or None with the `reason` it is not worked out, and how many of the`Use`s that hold the limit have no amount, so are not in it. `as_of` is the day of the newest list that was read, None where it is not known (`used` reads no list). |
| [Utilization](classes/Utilization/index.md) | The limit row in force for a facility and what is used of it: what a page draws of one facility. |

## Functions

| Function | Description |
| :--- | :--- |
| [total](functions/total.md) | The `Total` of `utilizations`, one for each facility of one currency. |
| [used](functions/used.md) | The `Used` of a facility on `day` under the rule `restoration`, from its `uses` (those the lists dated no later than`day` give). Reads nothing: the database is read by `used_by_facility`. |
| [used_by_facility](functions/used_by_facility.md) | `{facility id: Utilization}` on `day` for the facilities that have a limit in force on it, `rows` being the`FacilityLimit` rows, newest first, of which `FacilityLimit.standing_in` picks those. |
| [without_facility](functions/without_facility.md) | `{kind of list: how many}` of the bank lists dated no later than `day` that name no facility, for the kinds that have any. They take nothing from the limit of any facility. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [NO_AMOUNT](attributes/NO_AMOUNT.md) | Kode alasan (`'no_amount'`) ketika seluruh item `Use` penahan limit tidak mencantumkan nominal. |
| [NO_LISTS](attributes/NO_LISTS.md) | Kode alasan (`'no_lists'`) ketika belum ada daftar bank pada atau sebelum tanggal acuan untuk fasilitas terkait. |
| [NO_RULE](attributes/NO_RULE.md) | Kode alasan (`'no_rule'`) ketika baris limit fasilitas tidak memiliki aturan pemulihan (`restoration`) yang dikenali. |
| [RESTORATION](attributes/RESTORATION.md) | Pemetaan nilai `finance.Restoration` ke fungsi yang menyaring daftar `Use` yang masih membebani limit fasilitas. |
| [WHY](attributes/WHY.md) | Pemetaan kode alasan tidak terhitungnya penggunaan limit ke kalimat penjelasan bagi pembaca. |
| [ZERO](attributes/ZERO.md) | Konstanta `Decimal('0')` yang digunakan sebagai titik awal penjumlahan pemakaian fasilitas. |

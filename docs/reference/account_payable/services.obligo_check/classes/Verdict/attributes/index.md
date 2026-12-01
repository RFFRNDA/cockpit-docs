# Attributes (Verdict)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [found](found.md) | `bool` | Penanda boolean apakah nomor BTD baris ditemukan pada Check No minimal satu `ErpPayment`. |
| [gaps](gaps.md) | `tuple` | Tuple nama kolom wajib lengkapi yang masih kosong pada `ObligoLine` terkait. |
| [gaps_why](gaps_why.md) | - | `gaps` as sentences, and '' for a line that leaves none empty. |
| [names_vendor](names_vendor.md) | - | The line says whose it is; one that does not has no vendor to compare with the payments'. |
| [odd](odd.md) | - | Whether the line is for someone to look at: the payments say something is wrong, or a cell is empty. |
| [payees](payees.md) | `tuple` | Tuple terurut nama vendor atau partner dari pembayaran ERP yang memuat nomor BTD tersebut. |
| [problem](problem.md) | - | What the payments say is odd about the line, the one rule for every reader: `MISSING` when no payment carries its BTD, `OTHER_VENDOR` when some do and none is its vendor's, else None. A line with no vendor has none to compare, so it is only ever missing. |
| [vendor_matches](vendor_matches.md) | `bool` | Penanda boolean apakah ada pembayaran pembawa BTD yang berasal dari vendor yang sama dengan baris Obligo. |
| [why](why.md) | - | `problem` as a sentence, the one every reader shows, and '' for a line with none. A fact: the payment may only not have come in yet, so it never says the bank is wrong. |

# Verdict

NamedTuple hasil evaluasi satu `ObligoLine` terhadap pembayaran pembawa BTD, kecocokan vendor, dan kekosongan kolomnya.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.obligo_check`
- **Bases:** `NamedTuple`

```python
class Verdict
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [found](attributes/found.md) | Penanda boolean apakah nomor BTD baris ditemukan pada Check No minimal satu `ErpPayment`. |
| [gaps](attributes/gaps.md) | Tuple nama kolom wajib lengkapi yang masih kosong pada `ObligoLine` terkait. |
| [gaps_why](attributes/gaps_why.md) | `gaps` as sentences, and '' for a line that leaves none empty. |
| [names_vendor](attributes/names_vendor.md) | The line says whose it is; one that does not has no vendor to compare with the payments'. |
| [odd](attributes/odd.md) | Whether the line is for someone to look at: the payments say something is wrong, or a cell is empty. |
| [payees](attributes/payees.md) | Tuple terurut nama vendor atau partner dari pembayaran ERP yang memuat nomor BTD tersebut. |
| [problem](attributes/problem.md) | What the payments say is odd about the line, the one rule for every reader: `MISSING` when no payment carries its BTD, `OTHER_VENDOR` when some do and none is its vendor's, else None. A line with no vendor has none to compare, so it is only ever missing. |
| [vendor_matches](attributes/vendor_matches.md) | Penanda boolean apakah ada pembayaran pembawa BTD yang berasal dari vendor yang sama dengan baris Obligo. |
| [why](attributes/why.md) | `problem` as a sentence, the one every reader shows, and '' for a line with none. A fact: the payment may only not have come in yet, so it never says the bank is wrong. |

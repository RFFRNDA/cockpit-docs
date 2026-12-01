# account_payable.services.vendor_lookalikes

Vendors whose names read alike, for Treasury to say whether they are one vendor (the attention page).

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.vendor_lookalikes`

## Remarks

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
in integers: a float would put some of them one trigram off. The score is the Dice of the trigrams alone, on purpose not`textmatch.score` that the fund-source lookalikes read (a containment mix, ranked over a few hundred names, not over
every vendor); a change to `SCORE` or `MIN_LETTERS` gives the kept pairs another digest, so they are found again.

## Classes

| Class | Description |
| :--- | :--- |
| [Lookalike](classes/Lookalike/index.md) | Two vendors, as `VendorDistinct.pair` orders them, and how alike their names are (exactly, as a fraction). |

## Functions

| Function | Description |
| :--- | :--- |
| [find](functions/find.md) | `[Lookalike]` among `names`, a list of `(vendor id, name)`, the most alike first. |
| [pairs](functions/pairs.md) | The `Lookalike`s among the vendors that Treasury has not said are two, the most alike first. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CACHE_KEY](attributes/CACHE_KEY.md) | Kunci cache bersama untuk menyimpan daftar pasangan vendor mirip beserta digest nama vendor. |
| [MIN_LETTERS](attributes/MIN_LETTERS.md) | Batas minimum jumlah huruf non-spasi (`5`) setelah penghapusan bentuk badan hukum agar nama vendor ikut dibandingkan. |
| [SCORE](attributes/SCORE.md) | Ambang minimum skor Dice trigram (`Fraction(4, 5)`) agar dua vendor ditawarkan sebagai pasangan bernama mirip. |

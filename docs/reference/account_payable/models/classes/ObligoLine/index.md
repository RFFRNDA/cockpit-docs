# ObligoLine

One row of an Obligo list: the BTD, and the vendor and the day it falls due when whoever pasted it knows them.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ObligoLine
```

## Remarks

Whoever knows which BTDs are on the list is not always who knows the vendor or the due date, so the BTD is the only
cell a line must have and `gaps` says which of the others is still empty. The same BTD twice in one list is
allowed: finding that is what the list is read for. Rows keep the order they were pasted in (`pk`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal Tagihan yang dicatat pada baris Obligo dalam mata uang fasilitas terkait. |
| [btd](attributes/btd.md) | Relasi foreign key ke `Btd` nomor BTD pada baris daftar Obligo ini. |
| [disbursed_days](attributes/disbursed_days.md) | Days from the disbursement to today, or None while the line has none. Counted when asked, never stored. |
| [disbursed_on](attributes/disbursed_on.md) | Tanggal pencairan dana oleh bank kepada vendor untuk BTD terkait, jika ada. |
| [due_date](attributes/due_date.md) | Tanggal jatuh tempo BTD pada baris Obligo, jika tersedia. |
| [GAP_CELLS](attributes/GAP_CELLS.md) | Tuple nama field (`'vendor'`, `'due_date'`) yang diperiksa untuk mendeteksi kekosongan data baris Obligo. |
| [GAP_EXCUSED_BY](attributes/GAP_EXCUSED_BY.md) | Pemetaan field yang dikecualikan dari `gaps` apabila field pasangannya terisi (`due_date` dikecualikan oleh `disbursed_on`). |
| [gaps](attributes/gaps.md) | The `GAP_CELLS` the line leaves empty, in their order. Read off the line itself and stored nowhere, so filling a cell in is all it takes for the line to be complete. |
| [obligo_list](attributes/obligo_list.md) | Relasi foreign key ke `ObligoList` yang memuat baris ini. |
| [vendor](attributes/vendor.md) | Relasi opsional ke `Vendor` yang tercatat pada baris Obligo. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `ObligoLine` untuk urutan penyimpanan `pk` dan constraint agar `amount` tidak negatif. |

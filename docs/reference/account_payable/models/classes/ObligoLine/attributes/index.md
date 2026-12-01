# Attributes (ObligoLine)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal Tagihan yang dicatat pada baris Obligo dalam mata uang fasilitas terkait. |
| [btd](btd.md) | - | Relasi foreign key ke `Btd` nomor BTD pada baris daftar Obligo ini. |
| [disbursed_days](disbursed_days.md) | - | Days from the disbursement to today, or None while the line has none. Counted when asked, never stored. |
| [disbursed_on](disbursed_on.md) | - | Tanggal pencairan dana oleh bank kepada vendor untuk BTD terkait, jika ada. |
| [due_date](due_date.md) | - | Tanggal jatuh tempo BTD pada baris Obligo, jika tersedia. |
| [GAP_CELLS](GAP_CELLS.md) | - | Tuple nama field (`'vendor'`, `'due_date'`) yang diperiksa untuk mendeteksi kekosongan data baris Obligo. |
| [GAP_EXCUSED_BY](GAP_EXCUSED_BY.md) | - | Pemetaan field yang dikecualikan dari `gaps` apabila field pasangannya terisi (`due_date` dikecualikan oleh `disbursed_on`). |
| [gaps](gaps.md) | - | The `GAP_CELLS` the line leaves empty, in their order. Read off the line itself and stored nowhere, so filling a cell in is all it takes for the line to be complete. |
| [obligo_list](obligo_list.md) | - | Relasi foreign key ke `ObligoList` yang memuat baris ini. |
| [vendor](vendor.md) | - | Relasi opsional ke `Vendor` yang tercatat pada baris Obligo. |

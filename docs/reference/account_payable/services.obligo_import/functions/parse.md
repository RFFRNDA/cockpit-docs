# parse

The lines of a pasted sheet: `Pasted(rows, problems, unread)`; `rows` is`[(sheet line, Line)]` and `problems` is `[(sheet line, why not)]`.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.obligo_import`

```python
def parse(text)
```

## Remarks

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

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `text` | - | - |

# OpeningBalance

The cash a fund source holds in one currency at the start of `date`, as Treasury wrote it down.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class OpeningBalance
```

## Remarks

A row is never changed. A correction is another row for the same date, currency and source, and the balance of a
position (a source in a currency; no source is the position of its currency) on a date is its row with the highest
id (`on`). A payment proposal points at the rows it rests on with `PROTECT`; deleting a row takes it off those
proposals first (`cash_balance_delete`), so what is left to stop a delete is a pointer that screen does not know.

A position Treasury has not written for a day is read as the last balance of that position written before it
(`standing_on`), each position on its own: a balance stands until a row of its position with a later `date` ends
it, or past its `expiry_date`, the last day it stands (empty: it goes on). A position whose newest row has expired
has nothing, and the older rows of it do not come back. Nothing is written for that day: the row read keeps its
own `date`, which says whose day it is. The company's cash on a day is the rows standing on it, one per position,
and its IDR total is each amount at the rate of that day (`total_idr`). A source that stops being counted is ended
by an `expiry_date` on its row, written as a correction like any other change, as a currency is.

What the company can still draw on its credit lines is not a balance written here: it is worked out from the
facilities and the bank's lists (`account_payable.services.facility_usage`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | DecimalField saldo kas awal pada `date` dengan nilai tidak negatif (`>= 0`). |
| [currency](attributes/currency.md) | ForeignKey (`PROTECT`) ke `Currency` untuk mata uang saldo pembuka. |
| [date](attributes/date.md) | DateField tanggal mulai berlakunya saldo pembuka ini. |
| [entered_at](attributes/entered_at.md) | DateTimeField (`auto_now_add=True`) waktu pencatatan saldo pembuka. |
| [entered_by](attributes/entered_by.md) | ForeignKey opsional (`SET_NULL`, non-editable) ke model user pencatat saldo pembuka. |
| [EXPIRY_BEFORE_DAY](attributes/EXPIRY_BEFORE_DAY.md) | Konstanta pesan validasi ketika `expiry_date` lebih awal daripada `date`. |
| [expiry_date](attributes/expiry_date.md) | DateField opsional hari terakhir berlakunya baris saldo ini. |
| [is_idr](attributes/is_idr.md) | Property boolean yang bernilai `True` jika mata uang saldo ini adalah IDR. |
| [label](attributes/label.md) | The amount as a reader writes it: `Rp 1.000.000`, `USD 2.500,50`. |
| [order_key](attributes/order_key.md) | Where the position sits in a list: rupiah first, then by symbol, then the cash nobody named, then by source. |
| [position](attributes/position.md) | Property yang mengembalikan tuple `(source_id, currency_id)` sebagai kunci posisi saldo via `position_of`. |
| [source](attributes/source.md) | ForeignKey opsional (`PROTECT`) ke `FundSource` pemilik kas atau `None` jika tanpa sumber. |
| [title](attributes/title.md) | What the screens call this position when they name one: `Kas BNI USD`, or `USD` for the cash nobody named. |
| [writer](attributes/writer.md) | Who wrote it, as a name; empty once that account is gone. |

## Methods

| Method | Description |
| :--- | :--- |
| [audit_text](methods/audit_text.md) | `rows` as the audit log keeps them: source, amount, day and id of each, so the row can be found again. |
| [by_day](methods/by_day.md) | `{date: [rows, newest first]}` for the dates from `first` to `last`, both included. |
| [clean](methods/clean.md) | Memvalidasi bahwa `expiry_date` tidak mendahului `date` dan melempar `ValidationError` jika melanggar. |
| [idr_on](methods/idr_on.md) | This amount in IDR at the rate of `day`; None when its currency has no rate at all. |
| [on](methods/on.md) | The balances written for `day`: the newest row of each position, or an empty list. |
| [position_of](methods/position_of.md) | What a later row replaces: the same source in the same currency. No source is a position of its own. |
| [rate_on](methods/rate_on.md) | ``(rate, the date that rate is of)`` that `idr_on` prices this amount with; None for rupiah or without a rate. |
| [standing_by_day](methods/standing_by_day.md) | `{day: balances standing on it}` for each day from `first` to `last`; a day nothing stands on maps to []. |
| [standing_on](methods/standing_on.md) | The balances that stand for `day`, IDR first: see `standing_by_day`. |
| [standing_on_written_days](methods/standing_on_written_days.md) | `[(day, balances standing on it)]` for each day something was written, newest first. |
| [stands_in_on](methods/stands_in_on.md) | Does this row stand in for `day` without being its own, that is, is it carried from the day it was written? |
| [summary](methods/summary.md) | `rows` as a reader says them in one line, each with the source that holds it: `Rp 5.000.000 Kas BNI, USD 1.000`. |
| [total_idr](methods/total_idr.md) | The IDR the `rows` come to at the rates of `day`; None without rows, or when one has no rate. |
| [used_by](methods/used_by.md) | What points at this row with `PROTECT`: the owners, for a row that only joins an owner to it (`OWNER`). |
| [used_by_many](methods/used_by_many.md) | `{row.pk: what points at that row}`: one read per protecting relation, however many rows. |
| [written_after](methods/written_after.md) | The newest row of each position, of those dated on or before `day` and written after the row `pk`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan terbaru dulu (`-date`, `-id`), index `(date, id)`, serta check constraint untuk `amount >= 0` dan `expiry_date >= date`. |

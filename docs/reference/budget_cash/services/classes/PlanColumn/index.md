# PlanColumn

One column of the monthly material plan: the months from `first` to `last`, or the undated.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class PlanColumn(label: str = '', first: date | None = None, last: date | None = None, undated: bool = False, total: bool = False, title: str = '')
```

## Remarks

A month column has one month at both ends and no label, so the page writes the month.
An open end reaches every month on that side.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [first](attributes/first.md) | Tanggal bulan awal yang dicakup kolom rencana ini, atau `None` jika terbuka. |
| [label](attributes/label.md) | Label teks ringkas kolom (kosong untuk kolom satu bulan biasa). |
| [last](attributes/last.md) | Tanggal bulan akhir yang dicakup kolom rencana ini, atau `None` jika terbuka. |
| [title](attributes/title.md) | Teks keterangan tooltip mengenai isi dan sumber angka kolom rencana ini. |
| [total](attributes/total.md) | Penanda boolean apakah kolom ini berfungsi sebagai kolom total tahunan. |
| [undated](attributes/undated.md) | Penanda boolean apakah kolom ini menampung material yang belum memiliki tanggal kebutuhan. |

## Methods

| Method | Description |
| :--- | :--- |
| [amount](methods/amount.md) | What `spread` (`{month: rupiah}`, None for the undated) holds in this column; None when nothing. |

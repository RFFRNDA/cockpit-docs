# LedgerSearch

The text of the AP list's search box: one phrase, looked for where `_filter_entries` looks for it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`
- **Bases:** `Filter`

```python
class LedgerSearch(param, *, label='', lookup=(), default=None, help_text='', in_panel=True)
```

## Remarks

Not a `Search` and not a column of the table's query box: the text reaches into the ERP payments, the vendor and the
projects of an AP, which no one column holds, and a join to them would show an AP once for each payment that matches.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [kind](attributes/kind.md) | Penanda jenis kontrol filter (`'search'`) agar komponen tabel merendernya sebagai kotak pencarian teks. |

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menerapkan filter pencarian teks bebas `q` ke queryset `APEntry` melalui `_filter_entries`. |
| [read](methods/read.md) | Membaca nilai teks pencarian dari parameter query request dengan memangkas spasi ujungnya. |

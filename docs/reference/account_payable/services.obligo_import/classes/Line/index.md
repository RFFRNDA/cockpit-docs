# Line

The cells of one line of a list as `read_row` reads them.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.obligo_import`
- **Bases:** `NamedTuple`

```python
class Line
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal Tagihan bertipe `Decimal` hasil parsing baris Obligo, atau None bila kosong. |
| [btd](attributes/btd.md) | Nomor BTD hasil parsing dan normalisasi baris Obligo. |
| [disbursed_on](attributes/disbursed_on.md) | Tanggal pencairan bertipe `date` hasil parsing baris Obligo, atau None bila kosong. |
| [due_date](attributes/due_date.md) | Tanggal jatuh tempo bertipe `date` hasil parsing baris Obligo, atau None bila kosong. |
| [name](attributes/name.md) | Teks nama vendor hasil parsing baris Obligo, atau string kosong bila tidak diisi. |

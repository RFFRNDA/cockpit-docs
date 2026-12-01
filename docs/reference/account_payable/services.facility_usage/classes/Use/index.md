# Use

One document or BTD that the bank lists under a facility.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage`
- **Bases:** `NamedTuple`

```python
class Use
```

## Remarks

`since` is the day it was issued or disbursed (None: it was there from the start) and `until` the day it was repaid
(None: it is not repaid). `amount` is None when the list leaves it empty.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal penggunaan fasilitas dari dokumen atau BTD ini, atau None jika tidak tercantum di daftar bank. |
| [since](attributes/since.md) | Tanggal terbit dokumen atau pencairan BTD, atau None jika dianggap berlaku sejak awal. |
| [until](attributes/until.md) | Tanggal pelunasan dokumen atau tanggal penggantian daftar yang menghilangkannya, atau None jika belum dilunasi. |

# center_log_table_spec

Deklarasi tabel log entri kas untuk satu sisi.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_log_table_spec(side, sides=CENTER_LOG_SIDES)
```

## Remarks

Kepala kolom, panel filter, dan kaki bernomor halamannya dibaca dari daftar
ini, jadi ketiganya tidak bisa berbeda pendapat tentang kolom mana yang ada
dan bagaimana ia disaring (06 §2).

Tiga tebakan yang dibiarkan apa adanya karena memang sudah benar: ``date``
jadi dua kotak tanggal, ``entry_type`` jadi chip Inflow/Outflow dari`choices` model, dan kolom center lawannya jadi chip berisi **center yang
benar-benar muncul di entri center ini** -- persis daftar yang jadi jawaban
tabel ini, dan `Choice.resolve` menurunkannya jadi kotak search sendiri
kalau ternyata lebih dari `CHOICE_MAX`.

Dua yang disebut sendiri:

* ``amount`` has no range boxes (``filter=None``): the column holds several
  currencies, and a bound on it would compare a thousand rupiah with a
  thousand dollars. It is in the search box instead, as ``amount``, and
  there it is compared in rupiah (``amount_idr_sql`` of
  :func:`center_log_entries`); an entry whose currency has no rate never
  passes a comparison.
* Actual/planned tidak punya kolom sendiri -- ia dicetak menempel pada
  Status, seperti di tabel yang digantikan halaman ini -- jadi ia berdiri
  sebagai filter tambahan. Bentuknya chip, bukan kotak centang yang ditebak
  `autodetect` dari `BooleanField`: kotak centang cuma bisa mengatakan
  "actual saja", sementara yang ditanyakan orang juga "planned saja".
  Nilainya ``True``/``False`` karena itu yang dibaca `BooleanField.to_python`
  kembali jadi boolean.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `side` | - | - |
| `sides` | - | `CENTER_LOG_SIDES` |

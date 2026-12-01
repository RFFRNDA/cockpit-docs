# center_log_entries

Entri kas satu sisi sebuah `CenterData`, sebelum satu filter pun dipakai.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_log_entries(side, center_data, sides=CENTER_LOG_SIDES)
```

## Remarks

``sides`` makes it read a `Project` just as well (`PROJECT_LOG_SIDES`); the lookup is the same.

Satu lookup langsung ke kolom center-nya. Sebelum kedua sisi digabung, ini
harus menyeberang FK ``<sisi>__name`` supaya **seluruh** baris center milik
master itu ikut terjaring -- tidak ada unique constraint yang menahan satu
master punya baris kembar di sisi yang sama, dan halaman yang menyaring
lewat satu id diam-diam menyembunyikan entri yang menunjuk kembarannya.
Keadaan itu tidak punya cara untuk lahir lagi.

``select_related`` menutup persis apa yang dicetak tiap baris: simbol mata
uang, dan center lawannya.

``id`` ikut jadi kunci urut. Tanggal saja tidak menentukan urutan secara
unik, dan paginasi atas urutan yang tidak pasti bisa menampilkan entri yang
sama di dua halaman sekaligus melewatkan yang lain.

``amount_idr_sql`` is what the search box compares ``amount`` against: the
column holds amounts in several currencies, and only rupiah can be put on
one side of ``>``.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `side` | - | - |
| `center_data` | - | - |
| `sides` | - | `CENTER_LOG_SIDES` |

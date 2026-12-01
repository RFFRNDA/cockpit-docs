# center_table_spec

Deklarasi tabel daftar center.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_table_spec()
```

## Remarks

Satu deklarasi dipakai tiga tempat sekaligus -- kepala kolom, panel filter,
dan kaki bernomor halaman -- jadi ketiganya tidak bisa berbeda pendapat
tentang kolom mana yang ada dan bagaimana ia disaring.

**Satu deklarasi, bukan satu per sisi.** Sebelum kedua model center
digabung, fungsi ini menerima ``kind`` dan membangun dua tabel yang berbeda
hanya pada model dan rute CRUD-nya -- salah satu dari tiga tempat di
codebase ini yang menuliskan ulang "dua sisi, aturan yang sama".

Ketiga kolom teksnya menyaring kolom hasil `with_display_columns`, yaitu
kembaran SQL dari property ``display_*`` yang benar-benar dicetak di layar.
Menyaring field mentahnya melewatkan baris yang di layar terbaca persis
cocok dengan yang diketik: ``display_name`` menaikkan ``description`` jadi
nama untuk setiap center hasil ETL, yang membuat filter atas ``name``
mencari nama proyek di kolom yang cuma memuat kodenya.
`Search`-nya disebut sendiri, tidak ditebak: jalan yang disaring adalah
annotate, bukan field model, jadi tidak ada field di ujungnya yang bisa
dibaca `autodetect` untuk menebak bentuk kontrolnya. Ini pintu override yang
memang disediakan `Column.filter`.

Tiga filter tidak lahir dari sebuah kolom, dan cuma satu di antaranya yang
berdiri di luar panel. Yang dua -- "In use" dan "Used as" -- bertanya ke
tabel entri kas, yang tidak punya kolom di tabel ini, dan keduanya tetap di
dalam panel: pemilih cakupan di luar panel disediakan untuk pilihan yang
**membagi habis** isi tabelnya (06 §6), sedangkan "pernah dipakai sebagai
cost" dan "sebagai revenue" justru saling beririsan -- satu proyek biasanya
keduanya.

Yang satu lagi, cakupan proyek utama, memenuhi keempat syarat itu dan
karena itu :class:`~ship_monitor.tables.Scope`. Ia menyaring kolom di baris
center itu sendiri, bukan bertanya ke tabel lain.

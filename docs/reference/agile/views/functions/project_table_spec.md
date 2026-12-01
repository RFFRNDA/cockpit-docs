# project_table_spec

Deklarasi tabel daftar project.

## Definition

- **Type:** Function
- **Namespace:** `agile.views`

```python
def project_table_spec()
```

## Remarks

Satu deklarasi dibaca tiga tempat sekaligus -- kepala kolom, panel filter,
dan kaki bernomor halaman -- jadi ketiganya tidak bisa berbeda pendapat soal
kolom mana yang ada dan bagaimana ia disaring.

Tidak satu kolom pun menyebut filternya sendiri, dan itu memang cukup:`key` dan `name` jadi kotak search, kedua kolom orang jadi chip berisi nama
yang benar-benar dipakai baris data, dan tiga kolom sisanya tidak menunjuk
field mana pun sehingga tidak dapat filter tanpa perlu menolak apa-apa --
dua kolom hitungan yang lahir dari annotate, dan kolom aksi. Tebakannya
dijelaskan di md_files/design/06 §3.

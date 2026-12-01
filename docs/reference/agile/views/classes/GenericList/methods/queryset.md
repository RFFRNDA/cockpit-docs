# queryset

Isi tabelnya, sebelum satu filter pun dipakai.

## Definition

- **Type:** Method
- **Namespace:** `agile.views`
- **Class:** `GenericList`

```python
def queryset()
```

## Remarks

Yang terbaru di atas: daftar ini dibuka untuk melihat apa yang baru
masuk, bukan untuk membaca arsipnya dari awal. `-id` menyusul sebagai
pemutus karena baris yang lahir dari satu berkas import bisa punya`created_at` yang sama persis, dan urutan yang tidak pasti membuat satu
baris muncul di dua halaman sekaligus sementara baris lain tidak muncul
di mana pun.

# GenericList

Deklarasi satu daftar generik modul agile.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`

```python
class GenericList(model: type, noun: str, title: str, desc: str, empty_hint: str, identifier_lookup: tuple[str, ...], related: tuple[str, ...] = (), prefetch: tuple[str, ...] = (), extra: tuple[Column, ...] = (), filter_threshold: int | None = 0)
```

## Remarks

`identifier_lookup` menyebut jalan ORM yang disaring kotak search kolom
penanda baris. Kolom itu mencetak `str()` barisnya, yang tidak menunjuk
field mana pun, jadi tanpa lookup ia tidak akan pernah dapat filter dan yang
terbaca di layar justru satu-satunya yang tidak bisa dicari.
`extra` adalah kolom milik model ini sendiri, diambil dari field form
create-nya, dan berdiri di antara penanda baris dan Created at. Sel-selnya
digambar `_generic_cell.html` menurut `key`-nya, jadi kolom baru butuh satu
cabang di sana.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [desc](attributes/desc.md) | Deskripsi ringkas yang ditampilkan di kepala halaman daftar generik. |
| [empty_hint](attributes/empty_hint.md) | Kalimat panduan yang menyertai ajakan mengisi tabel saat masih kosong. |
| [extra](attributes/extra.md) | Tuple deklarasi Column tambahan khusus milik model di antara identifier dan created_at. |
| [filter_threshold](attributes/filter_threshold.md) | Batas minimum jumlah baris agar bilah filter tampil dengan bawaan 0. |
| [identifier_lookup](attributes/identifier_lookup.md) | Tuple path lookup ORM yang digunakan kotak pencarian pada kolom identifier. |
| [model](attributes/model.md) | Kelas model Django yang ditampilkan oleh konfigurasi daftar ini. |
| [noun](attributes/noun.md) | Kata benda jamak untuk label jumlah baris pada TableSpec. |
| [prefetch](attributes/prefetch.md) | Tuple nama relasi balik untuk prefetch_related saat memuat queryset. |
| [related](attributes/related.md) | Tuple nama relasi untuk select_related saat memuat queryset. |
| [slug](attributes/slug.md) | Properti yang mengembalikan nama kelas model dalam huruf kecil sebagai pengenal URL. |
| [title](attributes/title.md) | Judul halaman yang ditampilkan untuk daftar generik ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [columns](methods/columns.md) | Kolom tabelnya untuk permintaan ini. |
| [queryset](methods/queryset.md) | Isi tabelnya, sebelum satu filter pun dipakai. |
| [route](methods/route.md) | Nama rute modul ini untuk sebuah aksi (`agile:sprint_update`). |
| [spec](methods/spec.md) | Membentuk instance TableSpec dari konfigurasi daftar ini sesuai hak akses tulis. |

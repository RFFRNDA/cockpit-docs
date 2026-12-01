# with_display_columns

Queryset center yang membawa ketiga kolom ``display_*`` sebagai kolom SQL.

## Definition

- **Type:** Function
- **Namespace:** `finance.models`

```python
def with_display_columns(queryset)
```

## Remarks

Kembaran SQL dari :func:`displayed_code` dan :func:`_named` -- yang
menghitung apa yang benar-benar tercetak di kolom Code, Name, dan
Description. Ada supaya yang **disaring** bisa jadi persis yang
**tergambar**.

Bedanya tinggal satu sekarang, dan itu pun cuma untuk baris yang namanya
kosong: kolom Name menggambar kodenya, jadi filter kolom Name harus
menemukannya lewat kode itu juga. Menyaring ``name`` mentah melewatkan
persis baris yang di layar terbaca cocok.

Dulu jauh lebih dari satu. `_named` lama menaikkan ``description`` jadi nama
untuk setiap center hasil ETL -- di sana ``name`` menyimpan kode proyek,
bukan namanya -- sehingga filter kolom Name selalu nol baris sementara
filter kolom Description menemukan baris yang selnya tergambar kosong.
Migrasi 0021 memindahkan namanya ke kolom Name, dan ketiga aturan tambalan
itu ikut pergi.

Ditulis di sini, berdampingan dengan kedua helper yang ditirunya, bukan di
modul view: dua aturan yang harus sepakat tapi tinggal di dua berkas hanya
sepakat sampai salah satunya disunting. `test_center_list` mengunci
kesepakatan itu baris per baris.

Yang tidak persis sama dan memang tidak perlu: ``TRIM`` SQL membuang spasi,
``str.strip()`` membuang seluruh whitespace. Keduanya cuma berbeda pada teks
yang memuat tab, yang tidak lahir dari satu pun jalur impor yang mengisi
tabel ini.

Menyaringnya tidak bisa memakai index -- tapi ``icontains`` memang tidak
pernah bisa, dengan atau tanpa annotate ini.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `queryset` | - | - |

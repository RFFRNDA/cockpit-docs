# ToCenterList

Alamat lama yang menyebut satu baris center, dialihkan ke daftarnya.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `RedirectView`

```python
class ToCenterList
```

## Remarks

Bukan ke baris yang senama: `cost-center/7/edit/` menyebut id baris`CostCenter`, dan tabel itu sudah tidak ada. Id 7 di tabel center yang
sekarang center yang sama sekali lain, jadi mengalihkannya ke halaman edit
center 7 berarti membuka baris yang keliru tanpa ada yang mengatakannya.
`get_redirect_url` dipanggil tanpa argumen dengan sengaja: `RedirectView`
meneruskan setiap kwarg URL ke `reverse`, dan `finance:center_list` tidak
menerima satu pun.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [pattern_name](attributes/pattern_name.md) | Nama rute URL tujuan pengalihan ke daftar center (`'finance:center_list'`). |
| [permanent](attributes/permanent.md) | Penanda bahwa redirect ke daftar center bersifat sementara (`False`). |
| [query_string](attributes/query_string.md) | Penanda agar query string permintaan lama tidak diteruskan saat redirect (`False`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_redirect_url](methods/get_redirect_url.md) | Mengembalikan URL `finance:center_list` via `super().get_redirect_url()` tanpa meneruskan kwarg URL. |

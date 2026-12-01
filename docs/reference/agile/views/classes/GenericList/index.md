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
| [desc](attributes/desc.md) | - |
| [empty_hint](attributes/empty_hint.md) | - |
| [extra](attributes/extra.md) | - |
| [filter_threshold](attributes/filter_threshold.md) | - |
| [identifier_lookup](attributes/identifier_lookup.md) | - |
| [model](attributes/model.md) | - |
| [noun](attributes/noun.md) | - |
| [prefetch](attributes/prefetch.md) | - |
| [related](attributes/related.md) | - |
| [slug](attributes/slug.md) | - |
| [title](attributes/title.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [columns](methods/columns.md) | Kolom tabelnya untuk permintaan ini. |
| [queryset](methods/queryset.md) | Isi tabelnya, sebelum satu filter pun dipakai. |
| [route](methods/route.md) | Nama rute modul ini untuk sebuah aksi (`agile:sprint_update`). |
| [spec](methods/spec.md) | - |

# NavNodeOverride

One admin adjustment to one static node or group of `landing_nav.TREE`.

## Definition

- **Type:** Class
- **Namespace:** `ship_monitor.models`
- **Bases:** `models.Model`

```python
class NavNodeOverride
```

## Remarks

Every field left blank keeps the value written in `TREE`, so a row only
stores what the admin actually changed. A key that later disappears from`TREE` is ignored at render time rather than raising.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [desc](attributes/desc.md) | Teks deskripsi pengganti untuk node navigasi, atau string kosong untuk mempertahankan deskripsi bawaan dari TREE. |
| [hidden](attributes/hidden.md) | Penanda apakah node beserta turunannya disembunyikan (True), ditampilkan (False), atau mengikuti nilai bawaan TREE (None). |
| [key](attributes/key.md) | Kunci unik node atau grup statis di landing_nav.TREE yang disesuaikan oleh baris override ini. |
| [position](attributes/position.md) | Urutan posisi node di antara saudara sejajarnya dengan 0 sebagai urutan pertama, atau None untuk mengikuti urutan di TREE. |
| [title](attributes/title.md) | Judul pengganti untuk node atau grup navigasi, atau string kosong untuk mempertahankan judul bawaan dari TREE. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi agar field desc dikosongkan apabila key merujuk pada sebuah NavGroup. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model NavNodeOverride yang menetapkan verbose_name. |

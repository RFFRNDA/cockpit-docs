# PersonaSwitchView

Berpindah persona saat demo. Tidak ada di produk.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `View`

```python
class PersonaSwitchView
```

## Remarks

Menggantikan pemilih investor yang cuma berdiri di halaman portofolio dan
cuma bisa berpindah antar investor. Alurnya melewati lima pihak, dan yang
perlu diperagakan justru pergantiannya -- surveyor memverifikasi, lalu
layar yang sama dilihat dari sisi investor.

Perpindahannya sendiri tidak menyentuh sesi login sama sekali; alasannya di
docstring `persona.py`.

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memeriksa izin persona.diizinkan dan keabsahan pilihan persona, memperbarui atau menghapus kunci sesi persona, lalu mengarahkan ke URL dari method tujuan. |
| [tujuan](methods/tujuan.md) | Halaman tempat mendarat sesudah persona-nya berganti. |

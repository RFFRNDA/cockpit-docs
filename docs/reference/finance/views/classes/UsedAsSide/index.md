# UsedAsSide

Chip "Cost center" / "Revenue center": pernah dipakai di sisi itu.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `Choice`

```python
class UsedAsSide(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

## Remarks

Menggantikan pemisahan yang dulu dikerjakan dua halaman. Selama `CostCenter`
dan `RevenueCenter` masih dua tabel, "center mana yang pernah jadi sumber
dana" terjawab oleh keanggotaan tabel; setelah digabung ia jadi pertanyaan
tentang entri, dan pertanyaan tentang entri adalah filter.
`Choice` biasa menyaring ``<lookup>__in``, yang tidak berlaku di sini: yang
disaring bukan nilai sebuah kolom melainkan ada tidaknya baris di tabel
lain. Yang ditimpa cuma :meth:`apply`; bentuk kontrolnya, pembacaan nilainya,
dan ringkasannya tetap milik `Choice`.

Dua chip yang tercentang sekaligus berarti **atau**, bukan dan: yang dicari
orang "pernah dipakai sebagai salah satu dari ini", sejalan dengan setiap
chip lain di panel yang sama.

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `CenterData` untuk center yang memiliki entri kas pada sisi `cost` atau `revenue` dengan logika OR. |

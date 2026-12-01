# get_object

Campaign yang diminta, kalau ia memang boleh dibaca dari luar.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.views`
- **Class:** `CampaignDetailView`

```python
def get_object(queryset=None)
```

## Remarks

Alamat halaman ini berurutan dan bisa diketik siapa saja, jadi
menyaring katalognya saja tidak menutup apa pun: campaign yang
dikembalikan meja review tetap terbuka lengkap dengan target dana dan
tabel imbal hasilnya, dan yang membacanya tidak punya cara tahu bahwa
yang dibacanya bukan penawaran.

Yang dijaga di sini bukan satu kemampuan melainkan sisi: sisi PT PAL
memang mengerjakan campaign yang belum terbuka -- itu justru
pekerjaannya.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `queryset` | - | `None` |

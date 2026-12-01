# IssuerView

Sisi PT PAL: dana yang masuk, pencairan, dan kewajiban ke investor.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `TemplateView`

```python
class IssuerView
```

## Remarks

Penjaganya bukan kerapian tampilan. Halaman ini menyebut nama tiap investor
berikut nominal penempatannya dan jadwal kewajiban yang jatuh tempo
untuknya; sebelum `ButuhIzin` dipasang, satu investor yang mengetik URL-nya
membaca portofolio seluruh investor lain.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.ISSUER yang menjaga halaman Issuer Desk. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/issuer.html' untuk halaman Issuer Desk. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyusun konteks Issuer Desk mencakup campaign, izin aksi, pencairan, jadwal jatuh tempo, kebutuhan pendanaan escrow dari _pendanaan, mutasi tertunda, order tertunda, dan simulasi_escrow. |

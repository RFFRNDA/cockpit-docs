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
| [izin](attributes/izin.md) | - |
| [template_name](attributes/template_name.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | - |

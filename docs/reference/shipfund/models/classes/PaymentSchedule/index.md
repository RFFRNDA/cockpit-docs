# PaymentSchedule

Satu baris pembayaran: kapan, berapa, pokok atau imbal hasil.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class PaymentSchedule
```

## Remarks

Bentuknya sama untuk ketiga skema. Yang membedakan `indikasi`: pada bagi
hasil nominalnya dihitung dari laba rencana dan bisa meleset, pada imbal
tetap ia pasti. Template membaca flag ini, bukan menyimpulkan sendiri dari
nama skema.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [dibayar_pada](attributes/dibayar_pada.md) | - |
| [indikasi](attributes/indikasi.md) | - |
| [jatuh_tempo](attributes/jatuh_tempo.md) | - |
| [jenis](attributes/jenis.md) | - |
| [JENIS_CHOICES](attributes/JENIS_CHOICES.md) | - |
| [nominal](attributes/nominal.md) | - |
| [order](attributes/order.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [urutan](attributes/urutan.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

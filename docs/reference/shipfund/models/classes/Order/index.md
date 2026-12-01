# Order

Satu penempatan dana oleh satu investor di satu campaign.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Order
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bank_setor](attributes/bank_setor.md) | - |
| [belum_dibayar](attributes/belum_dibayar.md) | - |
| [campaign](attributes/campaign.md) | - |
| [dibuat_pada](attributes/dibuat_pada.md) | - |
| [investor](attributes/investor.md) | - |
| [lunas_penuh](attributes/lunas_penuh.md) | Tiap baris jadwal order ini sudah dibayar? |
| [masih_menunggu_setoran](attributes/masih_menunggu_setoran.md) | Setoran untuk order ini masih boleh dibukukan? |
| [menunggu_dana](attributes/menunggu_dana.md) | - |
| [nominal](attributes/nominal.md) | - |
| [porsi_persen](attributes/porsi_persen.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [sudah_dibayar](attributes/sudah_dibayar.md) | - |
| [SUDAH_DISETOR](attributes/SUDAH_DISETOR.md) | - |
| [tanggal](attributes/tanggal.md) | - |
| [va_number](attributes/va_number.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [terbitkan_jadwal](methods/terbitkan_jadwal.md) | Cetak baris-baris pembayaran untuk order ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

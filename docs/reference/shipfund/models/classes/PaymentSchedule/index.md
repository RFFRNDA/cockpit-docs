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
| [dibayar_pada](attributes/dibayar_pada.md) | Tanggal aktual baris jadwal dikonfirmasi dibayar oleh kustodian. |
| [indikasi](attributes/indikasi.md) | Penanda boolean apakah nominal pembayaran masih bersifat indikasi karena bergantung pada proyeksi laba skema bagi hasil. |
| [jatuh_tempo](attributes/jatuh_tempo.md) | Tanggal jatuh tempo pembayaran baris jadwal kepada investor. |
| [jenis](attributes/jenis.md) | Jenis pembayaran pada baris jadwal sesuai pilihan pada JENIS_CHOICES. |
| [JENIS_CHOICES](attributes/JENIS_CHOICES.md) | Daftar pilihan jenis pembayaran jadwal yaitu IMBAL dan POKOK. |
| [nominal](attributes/nominal.md) | Jumlah nominal rupiah yang dijadwalkan untuk dibayar pada baris ini. |
| [order](attributes/order.md) | Relasi ForeignKey ke Order pemilik baris jadwal pembayaran. |
| [status](attributes/status.md) | Status pemrosesan pembayaran baris jadwal sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status pembayaran jadwal yaitu DIJADWALKAN, DIINSTRUKSIKAN, dan DIBAYAR. |
| [urutan](attributes/urutan.md) | Nomor urut baris pembayaran yang bersifat unik di dalam satu order. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

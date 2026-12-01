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
| [bank_setor](attributes/bank_setor.md) | Relasi ForeignKey opsional ke Bank asal transfer investor untuk penempatan dana ini. |
| [belum_dibayar](attributes/belum_dibayar.md) | Properti yang menjumlahkan nominal seluruh baris PaymentSchedule pada order ini yang belum berstatus DIBAYAR. |
| [campaign](attributes/campaign.md) | Relasi ForeignKey ke Campaign tujuan penempatan dana. |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pencatatan order penempatan dana secara otomatis. |
| [investor](attributes/investor.md) | Relasi ForeignKey ke Investor yang melakukan penempatan dana. |
| [lunas_penuh](attributes/lunas_penuh.md) | Tiap baris jadwal order ini sudah dibayar? |
| [masih_menunggu_setoran](attributes/masih_menunggu_setoran.md) | Setoran untuk order ini masih boleh dibukukan? |
| [menunggu_dana](attributes/menunggu_dana.md) | Properti yang bernilai True apabila order masih berstatus MENUNGGU_DANA. |
| [nominal](attributes/nominal.md) | Nominal dana dalam rupiah yang ditempatkan oleh investor. |
| [porsi_persen](attributes/porsi_persen.md) | Properti yang menghitung persentase porsi penempatan nominal terhadap target_dana campaign. |
| [status](attributes/status.md) | Status penempatan dana order sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status penempatan dana meliputi MENUNGGU_DANA, AKTIF, LUNAS, dan DIKEMBALIKAN. |
| [sudah_dibayar](attributes/sudah_dibayar.md) | Properti yang menjumlahkan nominal seluruh baris PaymentSchedule pada order ini yang sudah berstatus DIBAYAR. |
| [SUDAH_DISETOR](attributes/SUDAH_DISETOR.md) | Tuple status order ('AKTIF', 'LUNAS') yang menandakan dana transfer investor telah mendarat di escrow. |
| [tanggal](attributes/tanggal.md) | Tanggal dibuatnya penempatan dana order. |
| [va_number](attributes/va_number.md) | Nomor Virtual Account unik untuk order yang masih menunggu setoran sebagai pencocokan transfer di kustodian. |

## Methods

| Method | Description |
| :--- | :--- |
| [terbitkan_jadwal](methods/terbitkan_jadwal.md) | Cetak baris-baris pembayaran untuk order ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# BusinessProcess

Pilihan `TextChoices` yang mendefinisikan urutan tahapan proses pengadaan material.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.TextChoices`

```python
class BusinessProcess
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BIDDING](attributes/BIDDING.md) | Tahap proses pelelangan atau bidding pengadaan. |
| [CONTRACT](attributes/CONTRACT.md) | Tahap penandatanganan atau penerbitan kontrak. |
| [CUSTOM_CLEARANCE](attributes/CUSTOM_CLEARANCE.md) | Tahap pengurusan bea cukai dan hari tunggu di pelabuhan (hanya jalur impor). |
| [ETA_PAL](attributes/ETA_PAL.md) | Tahap perkiraan tiba pengiriman dari pelabuhan menuju galangan PT PAL. |
| [ETA_PORT](attributes/ETA_PORT.md) | Tahap tanggal tiba aktual barang di pelabuhan (`ATA Port`). |
| [LC_OPENED](attributes/LC_OPENED.md) | Tahap ketika Letter of Credit (LC) telah dibuka pada jalur impor. |
| [OPEN_LC](attributes/OPEN_LC.md) | Tahap proses pembukaan Letter of Credit (LC) untuk jalur impor. |
| [OPEN_SKBDN](attributes/OPEN_SKBDN.md) | Tahap proses pembukaan SKBDN untuk jalur lokal. |
| [PAYMENT](attributes/PAYMENT.md) | Tahap pembayaran (DP/TT) pada proses pengadaan. |
| [PR](attributes/PR.md) | Tahap awal Purchase Request (PR) dalam rantai pengadaan. |
| [PRODUCTION](attributes/PRODUCTION.md) | Tahap produksi atau manufaktur material oleh pemasok. |
| [QUOTATION](attributes/QUOTATION.md) | Tahap permintaan dan penerimaan penawaran harga (Quotation). |
| [RECEIVING](attributes/RECEIVING.md) | Tahap akhir penerimaan dan inspeksi barang (`Goods Receiving & Inspection`). |
| [SHIPMENT_DOCUMENT](attributes/SHIPMENT_DOCUMENT.md) | Tahap pemeriksaan dokumen pengapalan (`Shipment Document Check`). |
| [SHIPMENT_ETD](attributes/SHIPMENT_ETD.md) | Tahap perkiraan waktu keberangkatan pengiriman (`Shipment ETD`). |
| [SKBDN_OPENED](attributes/SKBDN_OPENED.md) | Tahap ketika SKBDN telah dibuka pada jalur lokal. |

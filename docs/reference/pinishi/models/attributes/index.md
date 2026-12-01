# Attributes (pinishi.models)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [INSTRUMENT_STAGES](INSTRUMENT_STAGES.md) | - | Pemetaan instrumen pembayaran bank (LC dan SKBDN) ke pasangan tahap pembukaan dan tahap sudah terbukanya di `BusinessProcess`. |
| [LEAD_TIME_STAGES](LEAD_TIME_STAGES.md) | - | Tuple tahapan `BusinessProcess` yang dicakup oleh lead time, mulai dari `PRODUCTION` hingga `RECEIVING`. |
| [LEAD_TIME_UNIT_DAYS](LEAD_TIME_UNIT_DAYS.md) | - | Konversi satuan lead time (`LeadTimeUnit`) ke jumlah hari per satuan dengan 1 bulan dihitung 30 hari. |
| [PROCUREMENT_ORIGIN_STAGES](PROCUREMENT_ORIGIN_STAGES.md) | - | Pemetaan klasifikasi pengadaan (`LOCAL` dan `IMPORT`) ke urutan tahapan `BusinessProcess` yang berlaku pada masing-masing jalur. |
| [SHIPMENT_STAGES](SHIPMENT_STAGES.md) | - | Tuple tahapan `BusinessProcess` yang boleh dicatat per pengiriman (`Shipment`), mulai dari `SHIPMENT_ETD` hingga `RECEIVING`. |
| [SINGKATAN_TAHAP](SINGKATAN_TAHAP.md) | - | Pemetaan kode tahap `BusinessProcess` ke label singkat untuk tampilan tabel material di layar. |
| [STAGE_OWNER](STAGE_OWNER.md) | - | Pemetaan setiap tahap `BusinessProcess` ke divisi pemiliknya (`BatchOwner`) untuk rekap tanggungan tim. |
| [URGENCY_HIGH_DAYS](URGENCY_HIGH_DAYS.md) | - | Batas selisih hari (14 hari) sebelum tanggal pakai atau tenggat mulai agar sebuah batch ditandai tingkat urgensi Segera. |
| [URGENCY_MEDIUM_DAYS](URGENCY_MEDIUM_DAYS.md) | - | Batas selisih hari (30 hari) sebelum tanggal pakai atau tenggat mulai agar sebuah batch ditandai tingkat urgensi Dekat. |

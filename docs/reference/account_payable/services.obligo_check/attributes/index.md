# Attributes (account_payable.services.obligo_check)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [CHUNK](CHUNK.md) | - | Batas jumlah nomor urut BTD (`200`) per satu query pencarian `ILIKE` di `payments_carrying`. |
| [GAP_WHY](GAP_WHY.md) | - | Pemetaan nama kolom `ObligoLine.GAP_CELLS` ke kalimat pesan kekurangan data saat kolom tersebut kosong. |
| [MISSING](MISSING.md) | - | Konstanta kode masalah (`'missing'`) ketika belum ada pembayaran ERP yang memuat nomor BTD baris Obligo. |
| [OTHER_VENDOR](OTHER_VENDOR.md) | - | Konstanta kode masalah (`'vendor'`) ketika BTD hanya muncul pada pembayaran milik vendor selain vendor baris Obligo. |
| [PROBLEMS](PROBLEMS.md) | - | Tuple kode masalah perbandingan BTD terhadap pembayaran ERP (`MISSING`, `OTHER_VENDOR`). |

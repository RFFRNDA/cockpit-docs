# Attributes (ImportedDocument)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [document_key](document_key.md) | - | Kunci nomor dokumen hasil `document_key` untuk mendeteksi dokumen sama saat unggah ulang. |
| [entry](entry.md) | - | Relasi one-to-one ke `APEntry` yang ditautkan ke baris impor dokumen ini. |
| [instrument](instrument.md) | - | Relasi opsional ke `PaymentInstrument` yang menjadi bagian kunci keunikan impor LC/SKBDN. |
| [origin](origin.md) | - | Asal jalur impor dokumen (`IMPORT_CSV` atau `IMPORT_INSTRUMENT`). |

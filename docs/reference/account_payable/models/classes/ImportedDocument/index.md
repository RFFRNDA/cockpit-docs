# ImportedDocument

The file row an AP was imported from, by the key a re-upload finds it with.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ImportedDocument
```

## Remarks

The key is the origin (`IMPORT_CSV` or `IMPORT_INSTRUMENT`), the instrument the row names (the CSV has no such
column) and the document number as `document_key` reads it, so "LC-1" and "lc 1" are one document. The database
holds it unique: two uploads at once, or the Add AP form beside an import, cannot make two APs of one document.
The instrument is the file's, part of the key; the AP's own `instrument` says how it is settled. An AP without a
row here was not imported: ERP made it, or someone typed it in the admin.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [document_key](attributes/document_key.md) | Kunci nomor dokumen hasil `document_key` untuk mendeteksi dokumen sama saat unggah ulang. |
| [entry](attributes/entry.md) | Relasi one-to-one ke `APEntry` yang ditautkan ke baris impor dokumen ini. |
| [instrument](attributes/instrument.md) | Relasi opsional ke `PaymentInstrument` yang menjadi bagian kunci keunikan impor LC/SKBDN. |
| [origin](attributes/origin.md) | Asal jalur impor dokumen (`IMPORT_CSV` atau `IMPORT_INSTRUMENT`). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `ImportedDocument` yang menjaga keunikan kunci dokumen per origin dan kelengkapan field instrumen. |

# account_payable.services.document_key

The identity of an LC/SKBDN document, shared by the Excel import and the ERP sync.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.document_key`

## Remarks

Treasury types the number as it reads on the document, and ERP carries it in
free text after the instrument's name, so the two agree only once everything
but letters and digits is dropped.

## Functions

| Function | Description |
| :--- | :--- |
| [document_key](functions/document_key.md) | Menormalisasi nomor dokumen atau nama menjadi huruf kecil dan angka saja dengan menghapus seluruh karakter non-alfanumerik. |

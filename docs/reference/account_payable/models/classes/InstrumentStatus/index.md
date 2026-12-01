# InstrumentStatus

The status Treasury gives an LC or SKBDN, as it writes it (`C`, `E`, ...), and the Status UPAS and Status Dokumen the bank's recap writes (`FacilityUsageDocument.upas_status`, `UpasStage.document_status`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class InstrumentStatus
```

## Remarks

The list is Treasury's and still growing, so a lookup table rather than choices. Rows are created on first use
(`named`), never by migration.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [name](attributes/name.md) | Kode atau nama status unik dokumen LC/SKBDN dalam huruf kapital. |

## Methods

| Method | Description |
| :--- | :--- |
| [named](methods/named.md) | Method kelas untuk mengambil atau membuat `InstrumentStatus` dari teks nama yang dipangkas dan diubah ke huruf kapital. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `InstrumentStatus` yang mengurutkan baris berdasarkan `name`. |

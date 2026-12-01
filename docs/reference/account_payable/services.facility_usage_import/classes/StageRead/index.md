# StageRead

Dataclass yang menampung data satu baris tahap UPAS hasil pembacaan sheet rekap bank sebelum disimpan.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage_import`

```python
class StageRead(started_on: datetime.date, due_on: datetime.date, settled_on: datetime.date | None, estimated_cost: Decimal | None, actual_cost: Decimal | None, settlement_amount: Decimal | None, document_status: str)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | Nominal realisasi biaya UPAS dari kolom `Realisasi Biaya UPAS`. |
| [document_status](attributes/document_status.md) | Teks status dokumen dari kolom `Status Dokumen` pada baris tahap UPAS. |
| [due_on](attributes/due_on.md) | Tanggal jatuh tempo tahap UPAS dari kolom `Jt Tempo UPAS`. |
| [estimated_cost](attributes/estimated_cost.md) | Nominal estimasi biaya UPAS dari kolom `Estimasi Biaya UPAS`. |
| [settled_on](attributes/settled_on.md) | Tanggal pelunasan tahap UPAS dari kolom `Tanggal Pelunasan`, jika ada. |
| [settlement_amount](attributes/settlement_amount.md) | Nominal pelunasan tahap UPAS dari kolom `Nominal Settlement`, jika ada. |
| [started_on](attributes/started_on.md) | Tanggal mulai tahap UPAS dari kolom `Tanggal mulai UPAS`. |

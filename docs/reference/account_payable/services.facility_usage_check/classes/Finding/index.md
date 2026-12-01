# Finding

NamedTuple yang merepresentasikan satu temuan hasil perbandingan dokumen rekap fasilitas terhadap register AP dan debit ERP.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage_check`
- **Bases:** `NamedTuple`

```python
class Finding
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [document](attributes/document.md) | Instance `FacilityUsageDocument` yang diperiksa pada temuan ini. |
| [facts](attributes/facts.md) | Kamus data pelengkap yang disubstitusikan ke template `WHY[result]`. |
| [result](attributes/result.md) | Kode string jenis temuan yang nilainya merupakan salah satu anggota `RESULTS`. |
| [why](attributes/why.md) | `result` as a sentence, the one every reader shows. |

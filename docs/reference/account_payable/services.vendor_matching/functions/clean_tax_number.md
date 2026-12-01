# clean_tax_number

The first of ``candidates`` that reads as an NPWP, as digits only; empty when none does.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.vendor_matching`

```python
def clean_tax_number(*candidates: str | None) -> str
```

## Remarks

ERP keeps the number in two columns that treasury fills by habit (`res_partner.nomor_npwp`, then `vat`), so
the caller lists them in the order to trust. It reads as an NPWP with 15 or 16 digits that are not all one
digit: a stricter shape than the data shows (none is longer than 16 on 22 Oct 2026) because joining two
vendors on a bad value cannot be undone, while a good one left out costs only a vendor left in two.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `candidates` | `str \| None` | `()` |

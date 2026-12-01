# resolve_vendor

``(vendor, would_create)`` untuk ``name``.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.vendor_matching`

```python
def resolve_vendor(name: str | None, partner_id: int | None = None, code: str | None = None, create: bool = True, is_vendor: bool | None = None, tax_number: str | None = None, merged: list | None = None) -> tuple[Vendor | None, bool]
```

## Remarks

``vendor`` selalu `None` kalau ``name`` bukan pola PT/CV -- itu bukan
kegagalan, melainkan keputusan "bukan vendor pihak ketiga" yang pemanggil
tidak boleh membedakannya dari "gagal dicari".

``partner_id`` (ERP `res_partner.id`), ``code`` (the ERP vendor code) and
``tax_number`` (`clean_tax_number` of the partner's NPWP) come from the sync;
a file gives the name only. The partner finds the vendor, the tax number
finds it for a partner not seen before and joins the vendors of two partners
that give the same one, and the code is only recorded on it. When two
vendors are joined, ``merged`` (if given) gets a ``(merged vendor's pk,
its name, vendor that took its place)`` tuple for each, so a caller that kept
the first can drop it.

``is_vendor`` overrides the name rule when the caller knows better, such as
the payer of an LC/SKBDN debit, whose name may carry no legal form at all.

``create=False`` mencari tanpa menulis -- dipakai ETL saat `--dry-run`.
``would_create`` tetap `True` di jalur itu kalau vendornya belum ada, jadi
pemanggil masih bisa menghitung "akan dibuat" tanpa baris itu sungguh
tertulis.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `name` | `str \| None` | - |
| `partner_id` | `int \| None` | `None` |
| `code` | `str \| None` | `None` |
| `create` | `bool` | `True` |
| `is_vendor` | `bool \| None` | `None` |
| `tax_number` | `str \| None` | `None` |
| `merged` | `list \| None` | `None` |

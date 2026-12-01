# applies_to

Apakah koreksi ini masih berlaku untuk hasil ETL sekarang.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `CashFlowEntryOverride`

```python
def applies_to(computed_code) -> bool
```

## Remarks

`computed_code` kode revenue center yang **baru saja** dihitung run ini.
Sama dengan merge base berarti sumbernya belum bergerak sejak koreksi
dibuat, jadi koreksinya masih menjawab keadaan yang sama.

Perbandingannya lewat `center_key`, aturan yang sama dengan yang dipakai
menyimpan kode center di seluruh repo ini -- kode yang sama berejaan
berbeda tidak boleh terbaca sebagai dua center.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `computed_code` | - | - |

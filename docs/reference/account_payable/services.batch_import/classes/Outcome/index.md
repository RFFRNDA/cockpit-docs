# Outcome

What one number of the list became: `kind` is an outcome code, `batch` the proposal when it went into one.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.batch_import`

```python
class Outcome(row: int, number: str, kind: str, batch: int | None = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [batch](attributes/batch.md) | ID `PaymentBatch` tempat nomor pembayaran masuk atau sudah berada. |
| [kind](attributes/kind.md) | Kode hasil penempatan atau masalah untuk nomor pembayaran terkait. |
| [number](attributes/number.md) | Teks nomor pembayaran dari baris daftar masukan. |
| [row](attributes/row.md) | Nomor baris 1-based posisi nomor ini dalam daftar masukan. |

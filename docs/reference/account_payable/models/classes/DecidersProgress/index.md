# DecidersProgress

How far the columns that decide before the final one are (`PaymentBatch.deciders_progress`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class DecidersProgress
```

## Remarks

`people` are theirs, `answered` how many of them have answered every line. With none there is nothing to wait for.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [answered](attributes/answered.md) | Jumlah penilai sebelum kolom finalizer yang sudah memberikan jawaban pada seluruh baris proposal. |
| [done](attributes/done.md) | Properti boolean yang bernilai benar ketika seluruh penilai pada `people` sudah selesai menjawab semua baris. |
| [people](attributes/people.md) | Daftar pengguna yang menempati kolom penilaian sebelum kolom finalizer. |
| [total](attributes/total.md) | Properti yang mengembalikan jumlah keseluruhan penilai di dalam `people`. |

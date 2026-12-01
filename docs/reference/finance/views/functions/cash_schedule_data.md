# cash_schedule_data

JSON slice of the schedule: the entries themselves, plus the balances.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def cash_schedule_data(request)
```

## Remarks

Totals, the daily series and the tables are all derived from ``entries`` on
the client, which lets it merge a fetched slice into what it already has.

Dipakai dua keadaan yang kelihatannya berbeda tapi menempuh jalan yang sama:
window yang digeser orangnya, dan window **pertama** saat halamannya baru
dibuka. Yang kedua dulu ditanam di dalam HTML; memindahkannya ke sini
membuat halaman itu terkirim tanpa menunggu satu entri pun dibaca, dan
sekaligus menghapus bentuk payload kedua yang harus dijaga tetap sejalan
dengan yang ini.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

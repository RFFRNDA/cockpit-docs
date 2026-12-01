# terbaru_per_target

Keadaan sekarang: satu baris terbaru per (app_label, target).

## Definition

- **Type:** Method
- **Namespace:** `agent_insight.models`
- **Class:** `AgentInsight`

```python
def terbaru_per_target(app_label=None)
```

## Remarks

Kursor tertinggi, bukan `created_at` terbaru, dan bukan `DISTINCT ON`.
Kursornya naik searah dengan waktu terbit karena feed-nya append-only,
jadi dua-duanya menjawab sama -- tapi kursor unik sedangkan dua insight
bisa lahir pada detik yang sama. `DISTINCT ON` cuma ada di PostgreSQL,
dan suite di repo ini juga dijalankan di atas SQLite.

Disaring di database, bukan di Python: jumlah proyek boleh tumbuh tanpa
halamannya ikut melambat.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_label` | - | `None` |

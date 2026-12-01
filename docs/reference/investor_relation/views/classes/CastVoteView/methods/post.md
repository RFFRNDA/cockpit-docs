# post

Memvalidasi pilihan suara dan status login pengguna, lalu menyimpan Vote secara atomik sambil menolak duplikasi suara per proposal melalui UniqueConstraint.

## Definition

- **Type:** Method
- **Namespace:** `investor_relation.views`
- **Class:** `CastVoteView`

```python
def post(request, pk)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

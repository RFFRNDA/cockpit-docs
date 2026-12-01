# AgentInsight

Satu insight tentang satu target, pada satu waktu.

## Definition

- **Type:** Class
- **Namespace:** `agent_insight.models`
- **Bases:** `models.Model`

```python
class AgentInsight
```

## Remarks

Amplopnya (app_label, target, summary, provider, waktu) sama untuk semua
agent selamanya. `body` bentuknya milik agent yang menulisnya: agent SCM
mengirim kesehatan, resume 4M+1, temuan, rekomendasi, dan perubahan sejak
laporan sebelumnya; agent berikutnya boleh mengirim bentuk lain tanpa
mengubah tabel ini.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [app_label](attributes/app_label.md) | - |
| [body](attributes/body.md) | - |
| [created_at](attributes/created_at.md) | - |
| [cursor](attributes/cursor.md) | - |
| [kesehatan](attributes/kesehatan.md) | Warna yang sudah diputuskan di seberang, kalau agent-nya mengirimnya. |
| [model_name](attributes/model_name.md) | - |
| [provider](attributes/provider.md) | - |
| [pulled_at](attributes/pulled_at.md) | - |
| [report_type](attributes/report_type.md) | - |
| [summary](attributes/summary.md) | - |
| [target](attributes/target.md) | - |
| [TARGET_ALL](attributes/TARGET_ALL.md) | - |
| [target_name](attributes/target_name.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [as_of](methods/as_of.md) | The row one agent wrote at `moment`, as another agent quotes it (target None: any target); None when no row was written then, an older one being another reading. A minute's slack each side: the two sides write the same moment with their own precision. |
| [riwayat](methods/riwayat.md) | Insight sebelumnya untuk target yang sama, terbaru dulu. |
| [terbaru](methods/terbaru.md) | One agent's latest row for `target` (None: any target, as `as_of`), written at or before `before` when given: the highest cursor, for the reason `terbaru_per_target` gives. None before the first one. |
| [terbaru_per_target](methods/terbaru_per_target.md) | Keadaan sekarang: satu baris terbaru per (app_label, target). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

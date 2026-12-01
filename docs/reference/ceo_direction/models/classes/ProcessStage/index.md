# ProcessStage

Model tahapan siklus proses pada satu StrategicDirection.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.models`
- **Bases:** `models.Model`

```python
class ProcessStage
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [completed_date](attributes/completed_date.md) | Tanggal penyelesaian tahapan proses yang bersifat opsional. |
| [element](attributes/element.md) | Relasi ke StrategicDirection pemilik tahapan proses. |
| [last_updated](attributes/last_updated.md) | Tanggal pembaruan terakhir tahapan proses yang diperbarui otomatis. |
| [notes](attributes/notes.md) | Catatan opsional terkait tahapan proses. |
| [stage_name](attributes/stage_name.md) | Nama tahapan proses berdasarkan pilihan StageChoices. |
| [status](attributes/status.md) | Status pengerjaan tahapan berdasarkan pilihan StatusChoices dengan bawaan Pending. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk keunikan kombinasi element dan stage_name serta urutan berdasarkan id. |
| `StageChoices` | Pilihan dua belas tahapan siklus hidup StrategicDirection dari Ideation hingga Post-Mortem Review. |
| `StatusChoices` | Pilihan status tahapan proses yaitu Pending, In Progress, Completed, dan Not Applicable. |

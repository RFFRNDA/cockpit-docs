# ProcessStage

Model tahapan lifecycle aktual milik sebuah `ShipElement` beserta status dan tanggal penyelesaiannya.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.models`
- **Bases:** `models.Model`

```python
class ProcessStage
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [completed_date](attributes/completed_date.md) | Tanggal diselesaikannya tahapan proses ini secara opsional. |
| [element](attributes/element.md) | FK ke `ShipElement` pemilik tahapan proses. |
| [last_updated](attributes/last_updated.md) | Tanggal pembaruan terakhir tahapan yang diisi otomatis saat disimpan. |
| [notes](attributes/notes.md) | Catatan tambahan mengenai pelaksanaan tahapan proses. |
| [stage_name](attributes/stage_name.md) | Nama tahapan proses milik elemen. |
| [status](attributes/status.md) | Status tahapan berdasarkan `ProcessStage.StatusChoices` dengan bawaan `PENDING`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan tahap menurut `id` dan mewajibkan keunikan pasangan `element` dan `stage_name`. |
| `StatusChoices` | Pilihan `TextChoices` untuk status tahapan proses (`Pending`, `In Progress`, `Completed`, `N/A`). |

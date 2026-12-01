# ExternalRef

One GitLab issue or merge request tied to a card.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class ExternalRef
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [iid](attributes/iid.md) | Nomor internal issue atau merge request di GitLab yang bernilai opsional sebelum sinkronisasi. |
| [issue](attributes/issue.md) | Relasi ke Issue Kanban yang tertaut dengan referensi eksternal ini. |
| [kind](attributes/kind.md) | Jenis referensi GitLab berdasarkan pilihan Kind yaitu issue atau mr. |
| [labels](attributes/labels.md) | Daftar nama label dalam JSON yang terakhir diterima dari GitLab. |
| [repository](attributes/repository.md) | Relasi ke RepositoryLink GitLab tempat item eksternal berada. |
| [state](attributes/state.md) | Status item di GitLab seperti opened, closed, atau merged. |
| [sync_error](attributes/sync_error.md) | Pesan galat dari percobaan sinkronisasi GitLab terakhir jika gagal. |
| [synced_at](attributes/synced_at.md) | Waktu sinkronisasi berhasil terakhir dengan GitLab. |
| [title](attributes/title.md) | Judul issue atau merge request dari GitLab. |
| [web_url](attributes/web_url.md) | URL halaman web issue atau merge request di GitLab. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | Pilihan jenis referensi GitLab yaitu Issue dan Merge request. |
| `Meta` | Konfigurasi metadata model untuk pengurutan serta unique constraint referensi GitLab per repository, kind, dan issue. |

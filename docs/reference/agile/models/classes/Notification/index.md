# Notification

Satu kabar Agile untuk satu user, dibaca lewat lonceng di kepala halaman.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `models.Model`

```python
class Notification
```

## Remarks

Bentuknya mengikuti `sourcing_registry.Notification` (path tujuan, bukan
nama rute), tapi tabelnya sendiri: yang itu kotak masuk vendor.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [body](attributes/body.md) | Isi teks pesan notifikasi Agile. |
| [created_at](attributes/created_at.md) | Waktu pembuatan notifikasi yang diisi otomatis. |
| [event](attributes/event.md) | Jenis peristiwa pemicu notifikasi berdasarkan Notification.Event. |
| [is_read](attributes/is_read.md) | Penanda boolean apakah notifikasi telah dibaca dengan bawaan False. |
| [recipient](attributes/recipient.md) | Relasi ke pengguna penerima notifikasi. |
| [target_url](attributes/target_url.md) | Snapshot path URL tujuan saat notifikasi dibuka. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Event` | Pilihan jenis peristiwa notifikasi yaitu Assigned dan Help asked. |
| `Meta` | Konfigurasi metadata model untuk pengurutan terbaru dan indeks pada recipient dan is_read. |

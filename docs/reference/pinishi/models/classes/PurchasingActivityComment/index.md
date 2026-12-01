# PurchasingActivityComment

Model komentar pengguna pada sebuah langkah aktivitas pengadaan (`PurchasingActivity`).

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class PurchasingActivityComment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [activity](attributes/activity.md) | FK ke `PurchasingActivity` yang dikomentari. |
| [author](attributes/author.md) | FK opsional ke akun pengguna penulis komentar. |
| [comment](attributes/comment.md) | Isi teks komentar pada aktivitas pengadaan. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar yang diisi otomatis saat baris dibuat. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan `project_id` melalui `activity` induknya. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan komentar terakhir yang diisi otomatis saat disimpan. |

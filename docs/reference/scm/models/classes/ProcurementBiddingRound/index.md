# ProcurementBiddingRound

Defines an active sourcing window where project material lists are opened up for vendor visibility and quotation submissions.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class ProcurementBiddingRound
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bid_deadline](attributes/bid_deadline.md) | Tanggal batas akhir pengajuan penawaran harga oleh vendor pada putaran tender. |
| [created_at](attributes/created_at.md) | Timestamp waktu dibuatnya putaran bidding pengadaan. |
| [is_published](attributes/is_published.md) | Penanda apakah daftar material putaran tender sudah dipublikasikan ke vendor. |
| [project](attributes/project.md) | Relasi ForeignKey ke `pinishi.Project` yang memiliki putaran bidding ini. |
| [title](attributes/title.md) | Judul putaran tender pengadaan material untuk proyek terkait. |

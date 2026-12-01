# PageVisit

How often one person opened one page on one day: what the "Quick Access" band ranks.

## Definition

- **Type:** Class
- **Namespace:** `ship_monitor.models`
- **Bases:** `models.Model`

```python
class PageVisit
```

## Remarks

One row per day rather than a running total, so the ranking reads a window (`pagevisit.VISIT_WINDOW_DAYS`) and
days past it can be deleted. `path` carries the object a page shows (`/account-payable/entries/12/`), never the
query string. `title` is the page's own `<title>` at the last visit, a label only.

Not registered in the admin: it is one person's browsing record, read only by the band on their own landing.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [count](attributes/count.md) | Jumlah kunjungan pengguna pada halaman (path) tersebut di tanggal (day) yang bersangkutan. |
| [day](attributes/day.md) | Tanggal terjadinya kunjungan halaman untuk pencatatan agregat harian. |
| [path](attributes/path.md) | Path URL halaman yang dikunjungi pengguna tanpa menyertakan query string. |
| [title](attributes/title.md) | Label judul halaman dari kunjungan terakhir untuk keperluan tampilan. |
| [user](attributes/user.md) | Relasi ForeignKey ke pengguna yang melakukan kunjungan halaman. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model PageVisit berupa unique constraint (user, path, day) dan indeks (user, day). |

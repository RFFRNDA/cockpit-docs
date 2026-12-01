# origin_page

Halaman asal pengguna kalau ia halaman pinishi milik `project_id`, selain itu None.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def origin_page(request, url, project_id)
```

## Remarks

`url` kiriman klien (`Referer` atau field `next`), jadi disaring tiga lapis:
host sendiri lewat `url_has_allowed_host_and_scheme()` (alasannya di
ship_monitor/redirects.py), path yang resolve ke salah satu `ORIGIN_PAGES`,
dan `project_id` di path itu sama dengan project record-nya. Lapis terakhir
yang menjaga md_files/design/13-tujuan-sesudah-simpan.md §2: halaman project
lain tidak pernah muncul sesudah simpan tanpa diminta.

Alamatnya dirakit ulang lewat `reverse()`. Yang terbawa dari kiriman klien
cuma query string-nya (panel dan filter), dan query string tidak bisa
mengubah host (§5).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `url` | - | - |
| `project_id` | - | - |

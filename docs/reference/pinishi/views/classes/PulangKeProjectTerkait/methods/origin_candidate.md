# origin_candidate

Halaman asal kiriman klien, belum disaring.

## Definition

- **Type:** Method
- **Namespace:** `pinishi.views`
- **Class:** `PulangKeProjectTerkait`

```python
def origin_candidate()
```

## Remarks

Saat halaman form dibuka (GET), `Referer` memang halaman tempat tombolnya
ditekan. Saat form dikirim (POST), `Referer` adalah halaman form itu
sendiri (md_files/design/13-tujuan-sesudah-simpan.md §3), jadi yang
dibaca field `next` yang dibawa form sejak ia dibuka.

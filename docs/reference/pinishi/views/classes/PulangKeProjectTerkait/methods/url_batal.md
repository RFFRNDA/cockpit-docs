# url_batal

Tujuan tombol Batal, dikirim ke template lewat `cancel_url`.

## Definition

- **Type:** Method
- **Namespace:** `pinishi.views`
- **Class:** `PulangKeProjectTerkait`

```python
def url_batal()
```

## Remarks

Halaman form punya dua jalan keluar dan keduanya harus mendarat di
tempat yang sama: Batal yang menunjuk landing modul membatalkan
sekaligus memindahkan pengguna ke project lain -- persis kerugian yang
dihindari `get_success_url()` di atas. Karena itu urutannya sama:
halaman asal yang lolos `origin_page()`, lalu panel record di
project-nya.

Bersandar pada `?project_id=` di sini tidak bertabrakan dengan larangan di
md_files/design/13-tujuan-sesudah-simpan.md §3, yang berlaku untuk
tujuan **sesudah simpan**: Batal tidak menyimpan apa pun, jadi yang
dicari halaman asal pengguna, bukan induk record yang baru tersimpan.

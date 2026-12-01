# url_batal

Tujuan tombol Batal, dikirim ke template lewat `cancel_url`.

## Definition

- **Type:** Method
- **Namespace:** `localization.views`
- **Class:** `PulangKeProjectTerkait`

```python
def url_batal()
```

## Remarks

Halaman form punya dua jalan keluar dan keduanya harus mendarat di
tempat yang sama: Batal yang menunjuk landing modul membatalkan
sekaligus memindahkan pengguna ke project lain -- persis kerugian yang
dihindari `get_success_url()` di atas.

Selama objeknya ada, tujuannya sama persis dengan Simpan; pada`UpdateView` dan `DeleteView` objek itu sudah terisi saat halaman
dirender. Yang tidak punya objek `CreateView`, dan di situ project
tujuannya tidak terbaca dari mana pun kecuali `?project_id=` yang
dibawa tautan Tambah di dashboard.

Bersandar pada query string di sini tidak bertabrakan dengan larangan di
md_files/design/13-tujuan-sesudah-simpan.md §3, yang berlaku untuk
tujuan **sesudah simpan**: Batal tidak menyimpan apa pun, jadi yang
dicari halaman asal pengguna, bukan induk record yang baru tersimpan.
Parameter yang tidak dikirim atau tidak berupa angka jatuh ke landing
modul, sama seperti sebelumnya.

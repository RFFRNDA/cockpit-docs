# LandingView

Halaman depan, yang untuk pengunjung tanpa sesi adalah halaman login.

## Definition

- **Type:** Class
- **Namespace:** `ship_monitor.views`
- **Bases:** `TemplateView`

```python
class LandingView
```

## Remarks

Form username/password dan tombol IM4 SSO ada di sini, bukan di `/admin/`,
dan `settings.LOGIN_URL` menunjuk ke sini. Karena itu view ini yang harus
tahu cara memulangkan orang ke halaman yang tadi dibukanya: yang
mengirimnya ke sini `AppAccessMiddleware` atau `serve_media`, dan keduanya
sudah menuliskan halaman itu di parameter `next`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [canvas](attributes/canvas.md) | Flag boolean yang menentukan apakah tampilan merender pohon modul penuh (canvas) alih-alih intent bar. |
| [template_name](attributes/template_name.md) | Nama template HTML (landing.html) yang dirender oleh LandingView. |

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Menangani permintaan GET dengan mengalihkan pengunjung tanpa sesi ke halaman login apabila canvas bernilai True. |
| [get_context_data](methods/get_context_data.md) | Menyusun context halaman depan berisi statistik ShipElement dan StrategicDirection, daftar proyek lokalisasi, status SSO, next_url, serta data navigasi bagi pengguna terautentikasi. |
| [post](methods/post.md) | Memproses POST logout (termasuk logout SSO Keycloak) atau autentikasi kredensial username dan password yang diteruskan ke two_factor_views.begin. |
| [tujuan_setelah_login](methods/tujuan_setelah_login.md) | `tujuan` kalau ia masih halaman di host ini, kalau tidak halaman depan. |

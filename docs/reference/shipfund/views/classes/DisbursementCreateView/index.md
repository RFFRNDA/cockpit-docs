# DisbursementCreateView

Mengajukan pencairan dana atas satu milestone yang sudah lolos.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `CreateView`

```python
class DisbursementCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas formulir DisbursementForm yang digunakan untuk mengajukan nominal, tanggal, dan catatan pencairan. |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.DISBURSEMENT_REQUEST yang membatasi pengajuan pencairan dana. |
| [model](attributes/model.md) | Kelas model Disbursement yang dibuat oleh view ini. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/disbursement_form.html' untuk formulir pengajuan pencairan. |

## Methods

| Method | Description |
| :--- | :--- |
| [dispatch](methods/dispatch.md) | Memuat Milestone terkait beserta campaign dan surveyor pemverifikasinya sebelum menjalankan alur CreateView. |
| [form_valid](methods/form_valid.md) | Memeriksa can_request_disbursement pada milestone, mengaitkan milestone ke instance Disbursement, menyimpan pengajuan, dan mengirim notifikasi. |
| [get](methods/get.md) | Mengarahkan keluar lewat _sudah_diajukan bila pengajuan pencairan milestone sudah ada, atau menampilkan formulir pengajuan baru. |
| [get_context_data](methods/get_context_data.md) | Menambahkan objek milestone dan campaign ke konteks template formulir pencairan. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyisipkan objek campaign dari milestone ke argumen DisbursementForm agar validasi nominal memeriksa dana tersedia escrow. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL halaman Issuer Desk sebagai tujuan redirect setelah pengajuan pencairan berhasil disimpan. |
| [post](methods/post.md) | Mengarahkan keluar lewat _sudah_diajukan bila pencairan sudah pernah dibuat, atau memproses pengiriman form pengajuan pencairan. |

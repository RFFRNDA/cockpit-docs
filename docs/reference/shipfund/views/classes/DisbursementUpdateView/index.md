# DisbursementUpdateView

Correct a disbursement request the admin has not approved yet.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `UpdateView`

```python
class DisbursementUpdateView
```

## Remarks

Counterpart of `DisbursementCreateView`: same roles, same form. Open while`Disbursement.boleh_diubah` holds (still `DIAJUKAN`, or `DITOLAK` and being
corrected). Saving a `DITOLAK` request resubmits it.

It saves with an UPDATE conditioned on the status, not `form.save()`: the
admin can approve between this page loading and being posted, and a plain`save()` would turn that `DISETUJUI` back into `DIAJUKAN` with an amount
the admin never read.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas formulir DisbursementForm yang dipakai untuk menyunting pengajuan pencairan. |
| [izin](attributes/izin.md) | Tuple scope izin yang merujuk pada izin DisbursementCreateView yaitu kemampuan.DISBURSEMENT_REQUEST. |
| [model](attributes/model.md) | Kelas model Disbursement yang disunting oleh view ini. |
| [queryset](attributes/queryset.md) | QuerySet Disbursement dengan select_related pada milestone__campaign dan milestone__diverifikasi_oleh. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/disbursement_form.html' untuk formulir penyuntingan pencairan. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Memeriksa boleh_mengeluarkan_dana pada campaign lalu memperbarui Disbursement ke status DIAJUKAN melalui query UPDATE bersyarat pada status BELUM_DISETUJUI. |
| [get](methods/get.md) | Memeriksa keterbukaan penyuntingan lewat _tertutup sebelum menampilkan formulir penyuntingan pencairan. |
| [get_context_data](methods/get_context_data.md) | Menambahkan objek milestone dan campaign milik pengajuan pencairan ke konteks template. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyisipkan campaign terkait ke argumen DisbursementForm untuk pengukuran sisa dana tersedia escrow. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL halaman Issuer Desk setelah perubahan pengajuan pencairan disimpan. |
| [post](methods/post.md) | Memeriksa status lewat _tertutup sebelum memproses pembaruan pengajuan pencairan. |

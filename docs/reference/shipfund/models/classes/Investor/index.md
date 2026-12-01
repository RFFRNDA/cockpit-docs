# Investor

Profil pemodal. Satu user, satu profil.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Investor
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bank_tujuan](attributes/bank_tujuan.md) | Relasi ForeignKey opsional ke Bank tujuan pengiriman imbal hasil dan pengembalian pokok investor. |
| [bisa_dibayar](attributes/bisa_dibayar.md) | Punya alamat pulang untuk imbal hasil dan pokoknya? |
| [boleh_menempatkan](attributes/boleh_menempatkan.md) | Properti yang bernilai True hanya jika status KYC investor sudah TERVERIFIKASI. |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pembuatan profil investor secara otomatis. |
| [has_kyc_document](attributes/has_kyc_document.md) | Did this investor upload anything an administrator can verify? |
| [kyc](attributes/kyc.md) | Status verifikasi KYC investor sesuai pilihan pada KYC_CHOICES. |
| [KYC_CHOICES](attributes/KYC_CHOICES.md) | Daftar pilihan status verifikasi KYC investor yaitu BELUM, PROSES, dan TERVERIFIKASI. |
| [KYC_NEEDS_DOCUMENT](attributes/KYC_NEEDS_DOCUMENT.md) | Pesan galat validasi ketika status KYC hendak ditetapkan TERVERIFIKASI tanpa dokumen identitas terunggah. |
| [nama](attributes/nama.md) | Nama lengkap atau nama entitas profil investor. |
| [nama_pemilik_rekening](attributes/nama_pemilik_rekening.md) | Nama pemilik rekening tujuan yang harus sesuai dengan nama pada dokumen KYC. |
| [rekening_tujuan](attributes/rekening_tujuan.md) | Nomor rekening bank tujuan pengiriman imbal hasil dan pokok milik investor. |
| [tipe](attributes/tipe.md) | Jenis investor (ritel atau institusi) sesuai pilihan pada TIPE_CHOICES. |
| [TIPE_CHOICES](attributes/TIPE_CHOICES.md) | Daftar pilihan tipe pemodal yaitu RITEL dan INSTITUSI. |
| [user](attributes/user.md) | Relasi OneToOneField ke akun pengguna pemilik profil pendanaan investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean_fields](methods/clean_fields.md) | Memvalidasi field model dan menolak penetapan status KYC TERVERIFIKASI apabila investor belum memiliki dokumen KYC terunggah. |

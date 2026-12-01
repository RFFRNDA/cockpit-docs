# Campaign

Satu proyek PT PAL yang dananya digalang.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Campaign
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ada_pencairan_cair](attributes/ada_pencairan_cair.md) | Ada tahap yang dananya benar-benar sudah keluar dari escrow? |
| [BELUM_DITAWARKAN](attributes/BELUM_DITAWARKAN.md) | - |
| [bersifat_indikasi](attributes/bersifat_indikasi.md) | - |
| [bobot_tahap](attributes/bobot_tahap.md) | Jumlah bobot seluruh tahap, dalam persen. |
| [boleh_diajukan](attributes/boleh_diajukan.md) | Masih bisa dikirim ke meja admin? |
| [boleh_dibatalkan](attributes/boleh_dibatalkan.md) | Masih bisa dibatalkan berikut pengembalian dana investornya? |
| [boleh_melaporkan_progres](attributes/boleh_melaporkan_progres.md) | Progres fisik tahapnya sudah berarti untuk dilaporkan? |
| [boleh_menerima_penempatan](attributes/boleh_menerima_penempatan.md) | Campaign ini boleh menerima penempatan dana hari ini? |
| [boleh_mengeluarkan_dana](attributes/boleh_mengeluarkan_dana.md) | Instruksi keluar dari rekening escrow campaign ini masih sah? |
| [bulan_per_periode](attributes/bulan_per_periode.md) | - |
| [catatan_review](attributes/catatan_review.md) | - |
| [catatan_skema](attributes/catatan_skema.md) | Peringatan yang wajib menempel pada skema tertentu, atau string kosong. |
| [dana_terkumpul](attributes/dana_terkumpul.md) | - |
| [deskripsi](attributes/deskripsi.md) | - |
| [dibuat_pada](attributes/dibuat_pada.md) | - |
| [DIGERAKKAN_UANG](attributes/DIGERAKKAN_UANG.md) | - |
| [ditinjau_oleh](attributes/ditinjau_oleh.md) | - |
| [ditinjau_pada](attributes/ditinjau_pada.md) | - |
| [diubah_pada](attributes/diubah_pada.md) | - |
| [judul](attributes/judul.md) | - |
| [kode_proyek](attributes/kode_proyek.md) | - |
| [laba_rencana](attributes/laba_rencana.md) | - |
| [minimum_ticket](attributes/minimum_ticket.md) | - |
| [nama_proyek](attributes/nama_proyek.md) | - |
| [nilai_proyek](attributes/nilai_proyek.md) | - |
| [owner](attributes/owner.md) | - |
| [pendanaan_belum_dibuka](attributes/pendanaan_belum_dibuka.md) | Tanggal bukanya belum sampai? |
| [pendanaan_sudah_ditutup](attributes/pendanaan_sudah_ditutup.md) | Tanggal tutupnya sudah lewat? |
| [perhitungan](attributes/perhitungan.md) | Skema campaign ini dalam bentuk yang dimengerti `calculations`. |
| [persen_terkumpul](attributes/persen_terkumpul.md) | - |
| [progres_dilaporkan](attributes/progres_dilaporkan.md) | Progres menurut laporan orang produksi, terverifikasi atau belum. |
| [progres_terverifikasi](attributes/progres_terverifikasi.md) | Progres yang sudah dilewatkan surveyor. |
| [rencana_belum_utuh](attributes/rencana_belum_utuh.md) | Kalimat yang menyebut apa yang menahan rencana ini dikirim ke review. |
| [setara_indikasi](attributes/setara_indikasi.md) | Indikasi imbal hasil setara persen per tahun pada laba rencana. |
| [shipyard](attributes/shipyard.md) | - |
| [sisa_dana](attributes/sisa_dana.md) | - |
| [skema](attributes/skema.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_BERJALUR_SENDIRI](attributes/STATUS_BERJALUR_SENDIRI.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [surveyor](attributes/surveyor.md) | - |
| [syarat](attributes/syarat.md) | Syarat campaign ini dalam bentuk yang dimengerti `calculations`. |
| [tahap_bentrok_urutan](attributes/tahap_bentrok_urutan.md) | pk tahap yang mulainya mendahului tahap bernomor lebih kecil. |
| [tanggal_buka](attributes/tanggal_buka.md) | - |
| [tanggal_tutup](attributes/tanggal_tutup.md) | - |
| [TANPA_PEKERJAAN_FISIK](attributes/TANPA_PEKERJAAN_FISIK.md) | - |
| [target_dana](attributes/target_dana.md) | - |
| [tenor_bulan](attributes/tenor_bulan.md) | - |
| [tidak_punya_kewajiban_lagi](attributes/tidak_punya_kewajiban_lagi.md) | Tiap penempatan yang pernah jadi uang sudah lunas? |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |
| [is_visible_to](methods/is_visible_to.md) | Whether the viewer may read this campaign: its page and its files. |
| [recount_raised](methods/recount_raised.md) | Lock this row, recount `dana_terkumpul` from the ledger, and save it. |
| [status_menurut_ledger](methods/status_menurut_ledger.md) | Status campaign ini menurut uang yang benar-benar sudah bergerak. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

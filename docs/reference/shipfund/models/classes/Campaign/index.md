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
| [BELUM_DITAWARKAN](attributes/BELUM_DITAWARKAN.md) | Tuple status campaign ('DRAFT', 'REVIEW', 'DITOLAK') yang belum pernah lolos meja review untuk ditawarkan ke publik. |
| [bersifat_indikasi](attributes/bersifat_indikasi.md) | Properti yang mengembalikan apakah imbal hasil skema campaign ini bersifat indikasi berdasarkan perhitungan.INDIKASI. |
| [bobot_tahap](attributes/bobot_tahap.md) | Jumlah bobot seluruh tahap, dalam persen. |
| [boleh_diajukan](attributes/boleh_diajukan.md) | Masih bisa dikirim ke meja admin? |
| [boleh_dibatalkan](attributes/boleh_dibatalkan.md) | Masih bisa dibatalkan berikut pengembalian dana investornya? |
| [boleh_melaporkan_progres](attributes/boleh_melaporkan_progres.md) | Progres fisik tahapnya sudah berarti untuk dilaporkan? |
| [boleh_menerima_penempatan](attributes/boleh_menerima_penempatan.md) | Campaign ini boleh menerima penempatan dana hari ini? |
| [boleh_mengeluarkan_dana](attributes/boleh_mengeluarkan_dana.md) | Instruksi keluar dari rekening escrow campaign ini masih sah? |
| [bulan_per_periode](attributes/bulan_per_periode.md) | Jumlah bulan jarak antar pembayaran imbal hasil terjadwal. |
| [catatan_review](attributes/catatan_review.md) | Catatan keputusan admin saat menyetujui, menolak, atau membatalkan campaign. |
| [catatan_skema](attributes/catatan_skema.md) | Peringatan yang wajib menempel pada skema tertentu, atau string kosong. |
| [dana_terkumpul](attributes/dana_terkumpul.md) | Salinan tersimpan jumlah dana investor terkumpul di ledger yang hanya diperbarui oleh recount_raised. |
| [deskripsi](attributes/deskripsi.md) | Uraian lengkap mengenai campaign pendanaan proyek kapal. |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pembuatan baris campaign secara otomatis. |
| [DIGERAKKAN_UANG](attributes/DIGERAKKAN_UANG.md) | Tuple status campaign ('AKTIF', 'TERPENUHI', 'BERJALAN') yang perubahannya masih dapat dipicu oleh pergerakan uang di ledger. |
| [ditinjau_oleh](attributes/ditinjau_oleh.md) | Relasi ForeignKey opsional ke akun admin yang terakhir meninjau atau membatalkan campaign. |
| [ditinjau_pada](attributes/ditinjau_pada.md) | Waktu terakhir campaign ditinjau atau dibatalkan oleh admin. |
| [diubah_pada](attributes/diubah_pada.md) | Waktu pembaruan terakhir baris campaign secara otomatis. |
| [judul](attributes/judul.md) | Judul penawaran campaign pendanaan. |
| [kode_proyek](attributes/kode_proyek.md) | Kode proyek pada sistem produksi tanpa ForeignKey keluar app agar modul Shipfund tetap mandiri. |
| [laba_rencana](attributes/laba_rencana.md) | Proyeksi laba proyek yang menjadi dasar seluruh perhitungan skenario pada halaman investor. |
| [minimum_ticket](attributes/minimum_ticket.md) | Nominal penempatan dana minimum per transaksi order investor. |
| [nama_proyek](attributes/nama_proyek.md) | Snapshot nama proyek saat campaign dibuka agar tidak berubah meski nama proyek induk berubah. |
| [nilai_proyek](attributes/nilai_proyek.md) | Nilai kontrak proyek yang menjadi plafon pengukuran target_dana dan laba_rencana. |
| [owner](attributes/owner.md) | Relasi ForeignKey opsional ke akun project owner yang mengajukan campaign. |
| [pendanaan_belum_dibuka](attributes/pendanaan_belum_dibuka.md) | Tanggal bukanya belum sampai? |
| [pendanaan_sudah_ditutup](attributes/pendanaan_sudah_ditutup.md) | Tanggal tutupnya sudah lewat? |
| [perhitungan](attributes/perhitungan.md) | Skema campaign ini dalam bentuk yang dimengerti `calculations`. |
| [persen_terkumpul](attributes/persen_terkumpul.md) | Properti yang menghitung persentase dana_terkumpul terhadap target_dana dalam rentang 0 sampai 100. |
| [progres_dilaporkan](attributes/progres_dilaporkan.md) | Progres menurut laporan orang produksi, terverifikasi atau belum. |
| [progres_terverifikasi](attributes/progres_terverifikasi.md) | Progres yang sudah dilewatkan surveyor. |
| [rencana_belum_utuh](attributes/rencana_belum_utuh.md) | Kalimat yang menyebut apa yang menahan rencana ini dikirim ke review. |
| [setara_indikasi](attributes/setara_indikasi.md) | Indikasi imbal hasil setara persen per tahun pada laba rencana. |
| [shipyard](attributes/shipyard.md) | Relasi ForeignKey opsional ke akun tim produksi yang melaporkan progres milestone. |
| [sisa_dana](attributes/sisa_dana.md) | Properti yang menghitung sisa kebutuhan pendanaan dari selisih target_dana dan dana_terkumpul dengan batas bawah nol. |
| [skema](attributes/skema.md) | Relasi OneToOneField ke Scheme perhitungan imbal hasil yang dipakai campaign ini. |
| [status](attributes/status.md) | Status siklus hidup campaign saat ini sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_BERJALUR_SENDIRI](attributes/STATUS_BERJALUR_SENDIRI.md) | Tuple status campaign ('BERJALAN', 'SELESAI', 'BATAL') yang tidak boleh dipilih manual dari dropdown karena memiliki alur pemrosesan tersendiri. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status siklus hidup campaign mulai dari DRAFT hingga SELESAI atau BATAL. |
| [surveyor](attributes/surveyor.md) | Relasi ForeignKey opsional ke akun surveyor yang memverifikasi milestone campaign. |
| [syarat](attributes/syarat.md) | Syarat campaign ini dalam bentuk yang dimengerti `calculations`. |
| [tahap_bentrok_urutan](attributes/tahap_bentrok_urutan.md) | pk tahap yang mulainya mendahului tahap bernomor lebih kecil. |
| [tanggal_buka](attributes/tanggal_buka.md) | Tanggal dimulainya jendela penerimaan penempatan dana investor. |
| [tanggal_tutup](attributes/tanggal_tutup.md) | Tanggal berakhirnya jendela penerimaan penempatan dana investor. |
| [TANPA_PEKERJAAN_FISIK](attributes/TANPA_PEKERJAAN_FISIK.md) | Tuple status campaign ('DRAFT', 'REVIEW', 'DITOLAK', 'BATAL') yang tidak memperbolehkan pelaporan progres fisik. |
| [target_dana](attributes/target_dana.md) | Target total dana yang ingin dihimpun dari investor pada campaign ini. |
| [tenor_bulan](attributes/tenor_bulan.md) | Durasi total masa pendanaan campaign dalam satuan bulan. |
| [tidak_punya_kewajiban_lagi](attributes/tidak_punya_kewajiban_lagi.md) | Tiap penempatan yang pernah jadi uang sudah lunas? |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi urutan tanggal buka-tutup, batas target_dana dan laba_rencana terhadap nilai_proyek, minimum_ticket terhadap target_dana, serta keterbagian tenor_bulan oleh bulan_per_periode. |
| [is_visible_to](methods/is_visible_to.md) | Whether the viewer may read this campaign: its page and its files. |
| [recount_raised](methods/recount_raised.md) | Lock this row, recount `dana_terkumpul` from the ledger, and save it. |
| [status_menurut_ledger](methods/status_menurut_ledger.md) | Status campaign ini menurut uang yang benar-benar sudah bergerak. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# Attributes (Campaign)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ada_pencairan_cair](ada_pencairan_cair.md) | - | Ada tahap yang dananya benar-benar sudah keluar dari escrow? |
| [BELUM_DITAWARKAN](BELUM_DITAWARKAN.md) | - | Tuple status campaign ('DRAFT', 'REVIEW', 'DITOLAK') yang belum pernah lolos meja review untuk ditawarkan ke publik. |
| [bersifat_indikasi](bersifat_indikasi.md) | - | Properti yang mengembalikan apakah imbal hasil skema campaign ini bersifat indikasi berdasarkan perhitungan.INDIKASI. |
| [bobot_tahap](bobot_tahap.md) | - | Jumlah bobot seluruh tahap, dalam persen. |
| [boleh_diajukan](boleh_diajukan.md) | - | Masih bisa dikirim ke meja admin? |
| [boleh_dibatalkan](boleh_dibatalkan.md) | - | Masih bisa dibatalkan berikut pengembalian dana investornya? |
| [boleh_melaporkan_progres](boleh_melaporkan_progres.md) | - | Progres fisik tahapnya sudah berarti untuk dilaporkan? |
| [boleh_menerima_penempatan](boleh_menerima_penempatan.md) | - | Campaign ini boleh menerima penempatan dana hari ini? |
| [boleh_mengeluarkan_dana](boleh_mengeluarkan_dana.md) | - | Instruksi keluar dari rekening escrow campaign ini masih sah? |
| [bulan_per_periode](bulan_per_periode.md) | - | Jumlah bulan jarak antar pembayaran imbal hasil terjadwal. |
| [catatan_review](catatan_review.md) | - | Catatan keputusan admin saat menyetujui, menolak, atau membatalkan campaign. |
| [catatan_skema](catatan_skema.md) | - | Peringatan yang wajib menempel pada skema tertentu, atau string kosong. |
| [dana_terkumpul](dana_terkumpul.md) | - | Salinan tersimpan jumlah dana investor terkumpul di ledger yang hanya diperbarui oleh recount_raised. |
| [deskripsi](deskripsi.md) | - | Uraian lengkap mengenai campaign pendanaan proyek kapal. |
| [dibuat_pada](dibuat_pada.md) | - | Waktu pembuatan baris campaign secara otomatis. |
| [DIGERAKKAN_UANG](DIGERAKKAN_UANG.md) | - | Tuple status campaign ('AKTIF', 'TERPENUHI', 'BERJALAN') yang perubahannya masih dapat dipicu oleh pergerakan uang di ledger. |
| [ditinjau_oleh](ditinjau_oleh.md) | - | Relasi ForeignKey opsional ke akun admin yang terakhir meninjau atau membatalkan campaign. |
| [ditinjau_pada](ditinjau_pada.md) | - | Waktu terakhir campaign ditinjau atau dibatalkan oleh admin. |
| [diubah_pada](diubah_pada.md) | - | Waktu pembaruan terakhir baris campaign secara otomatis. |
| [judul](judul.md) | - | Judul penawaran campaign pendanaan. |
| [kode_proyek](kode_proyek.md) | - | Kode proyek pada sistem produksi tanpa ForeignKey keluar app agar modul Shipfund tetap mandiri. |
| [laba_rencana](laba_rencana.md) | - | Proyeksi laba proyek yang menjadi dasar seluruh perhitungan skenario pada halaman investor. |
| [minimum_ticket](minimum_ticket.md) | - | Nominal penempatan dana minimum per transaksi order investor. |
| [nama_proyek](nama_proyek.md) | - | Snapshot nama proyek saat campaign dibuka agar tidak berubah meski nama proyek induk berubah. |
| [nilai_proyek](nilai_proyek.md) | - | Nilai kontrak proyek yang menjadi plafon pengukuran target_dana dan laba_rencana. |
| [owner](owner.md) | - | Relasi ForeignKey opsional ke akun project owner yang mengajukan campaign. |
| [pendanaan_belum_dibuka](pendanaan_belum_dibuka.md) | - | Tanggal bukanya belum sampai? |
| [pendanaan_sudah_ditutup](pendanaan_sudah_ditutup.md) | - | Tanggal tutupnya sudah lewat? |
| [perhitungan](perhitungan.md) | - | Skema campaign ini dalam bentuk yang dimengerti `calculations`. |
| [persen_terkumpul](persen_terkumpul.md) | - | Properti yang menghitung persentase dana_terkumpul terhadap target_dana dalam rentang 0 sampai 100. |
| [progres_dilaporkan](progres_dilaporkan.md) | - | Progres menurut laporan orang produksi, terverifikasi atau belum. |
| [progres_terverifikasi](progres_terverifikasi.md) | - | Progres yang sudah dilewatkan surveyor. |
| [rencana_belum_utuh](rencana_belum_utuh.md) | - | Kalimat yang menyebut apa yang menahan rencana ini dikirim ke review. |
| [setara_indikasi](setara_indikasi.md) | - | Indikasi imbal hasil setara persen per tahun pada laba rencana. |
| [shipyard](shipyard.md) | - | Relasi ForeignKey opsional ke akun tim produksi yang melaporkan progres milestone. |
| [sisa_dana](sisa_dana.md) | - | Properti yang menghitung sisa kebutuhan pendanaan dari selisih target_dana dan dana_terkumpul dengan batas bawah nol. |
| [skema](skema.md) | - | Relasi OneToOneField ke Scheme perhitungan imbal hasil yang dipakai campaign ini. |
| [status](status.md) | - | Status siklus hidup campaign saat ini sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_BERJALUR_SENDIRI](STATUS_BERJALUR_SENDIRI.md) | - | Tuple status campaign ('BERJALAN', 'SELESAI', 'BATAL') yang tidak boleh dipilih manual dari dropdown karena memiliki alur pemrosesan tersendiri. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status siklus hidup campaign mulai dari DRAFT hingga SELESAI atau BATAL. |
| [surveyor](surveyor.md) | - | Relasi ForeignKey opsional ke akun surveyor yang memverifikasi milestone campaign. |
| [syarat](syarat.md) | - | Syarat campaign ini dalam bentuk yang dimengerti `calculations`. |
| [tahap_bentrok_urutan](tahap_bentrok_urutan.md) | - | pk tahap yang mulainya mendahului tahap bernomor lebih kecil. |
| [tanggal_buka](tanggal_buka.md) | - | Tanggal dimulainya jendela penerimaan penempatan dana investor. |
| [tanggal_tutup](tanggal_tutup.md) | - | Tanggal berakhirnya jendela penerimaan penempatan dana investor. |
| [TANPA_PEKERJAAN_FISIK](TANPA_PEKERJAAN_FISIK.md) | - | Tuple status campaign ('DRAFT', 'REVIEW', 'DITOLAK', 'BATAL') yang tidak memperbolehkan pelaporan progres fisik. |
| [target_dana](target_dana.md) | - | Target total dana yang ingin dihimpun dari investor pada campaign ini. |
| [tenor_bulan](tenor_bulan.md) | - | Durasi total masa pendanaan campaign dalam satuan bulan. |
| [tidak_punya_kewajiban_lagi](tidak_punya_kewajiban_lagi.md) | - | Tiap penempatan yang pernah jadi uang sudah lunas? |

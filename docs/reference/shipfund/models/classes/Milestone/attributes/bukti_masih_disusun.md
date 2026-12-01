# bukti_masih_disusun

Bukti tahap ini masih berkas kerja produksi, belum bahan pemeriksaan?

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Milestone`

## Remarks

Yang ditanyakan bukan "tahap ini sekarang di mana" melainkan "apakah ia
sudah pernah keluar dari tangan produksi" -- karena itu jawabannya
dibaca dari daftar status di atas, bukan dari `!= 'DIAJUKAN'`. Tahap
yang ditolak surveyor sudah pernah dibaca orang, dan bukti yang sudah
dibaca tidak boleh berubah di belakang pembacanya: yang keliru
dibiarkan berdiri dan yang benar diunggah sebagai berkas baru, supaya
apa yang ditolak masih bisa ditunjuk sesudahnya.

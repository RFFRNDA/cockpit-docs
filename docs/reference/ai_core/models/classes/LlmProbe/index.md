# LlmProbe

Satu baris per pemeriksaan kesehatan VM-LLM.

## Definition

- **Type:** Class
- **Namespace:** `ai_core.models`
- **Bases:** `models.Model`

```python
class LlmProbe
```

## Remarks

Ada karena batch terjadwal jalan tanpa orang di depan layar. Tanpa riwayat,
mesin model yang mati pukul 18.00 menghasilkan kegagalan senyap: laporannya
tidak terbit, tidak ada yang mengadu, dan baru ketahuan besok pagi. Tabel ini
yang membuat pertanyaan "mati sejak jam berapa" punya jawaban.

Kolomnya dicocokkan satu-satu dengan kembalian `vmllm.hidup()`, jadi
penyimpanannya meneruskan dict itu tanpa penerjemahan. Kalau bentuk di sana
berubah, yang di sini ikut -- dan itu disengaja: dua bentuk yang boleh
berbeda adalah dua bentuk yang akan berbeda.

**Periode gangguan sengaja BUKAN tabel sendiri.** "Mati dari jam X sampai Y"
diturunkan dari deretan `ok=False` yang berurutan lewat `rentang_mati()`.
Tabel yang menyimpan buka-tutup butuh logika buka-tutup, dan logika buka-tutup
yang bocor sekali akan bohong selamanya tanpa ada yang sadar -- sementara
deretan baris apa adanya tidak bisa bohong tentang apa pun selain dirinya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [checked_at](attributes/checked_at.md) | Waktu pemeriksaan kesehatan VM-LLM dilakukan sesuai nilai diperiksa_pada. |
| [JADWAL](attributes/JADWAL.md) | Konstanta penanda sumber pemeriksaan yang dijalankan sebelum batch terjadwal. |
| [jenis](attributes/jenis.md) | Kategori jenis status atau penyebab gangguan dari konstanta vmllm untuk penyaringan mesin. |
| [lama_ms](attributes/lama_ms.md) | Durasi respons atau waktu tunggu pemeriksaan VM-LLM dalam milidetik. |
| [model_name](attributes/model_name.md) | Daftar nama model aktif pada VM-LLM yang digabung koma hingga 100 karakter. |
| [ok](attributes/ok.md) | Status keberhasilan pemeriksaan kesehatan VM-LLM (True jika sehat, False jika gagal). |
| [PANTAU](attributes/PANTAU.md) | Konstanta penanda sumber pemeriksaan berkala VM-LLM. |
| [sebab](attributes/sebab.md) | Keterangan teks mengenai penyebab gangguan saat pemeriksaan VM-LLM gagal. |
| [source](attributes/source.md) | Sumber pemicu pemeriksaan kesehatan VM-LLM berdasarkan pilihan SUMBER. |
| [SUMBER](attributes/SUMBER.md) | Daftar pilihan sumber pemeriksaan kesehatan VM-LLM untuk field source. |

## Methods

| Method | Description |
| :--- | :--- |
| [dari_catatan](methods/dari_catatan.md) | Simpan kembalian `vmllm.hidup()` apa adanya. |
| [rentang_mati](methods/rentang_mati.md) | Periode gangguan, diturunkan dari deretan baris `ok=False`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata LlmProbe dengan urutan bawaan terbaru lebih dulu berdasarkan checked_at. |

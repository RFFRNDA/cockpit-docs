# Attributes (Exchange)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [answer](answer.md) | - | Teks jawaban yang diberikan oleh Secretary. |
| [asked_on](asked_on.md) | - | Kode proyek dari halaman tempat pertanyaan diajukan oleh pengguna. |
| [CHAT](CHAT.md) | - | Konstanta nilai route untuk jawaban obrolan ringan tanpa pembacaan data. |
| [created_at](created_at.md) | - | Waktu pencatatan baris tanya-jawab secara otomatis. |
| [flags](flags.md) | - | Daftar angka atau kode pada jawaban LLM yang tidak ditemukan di fakta sumber. |
| [intent](intent.md) | - | Nama intent pertanyaan yang terdeteksi oleh router Secretary. |
| [LLM](LLM.md) | - | Konstanta nilai route untuk jawaban LLM yang lolos validator. |
| [llm_calls](llm_calls.md) | - | Riwayat detail setiap panggilan LLM beserta jumlah token, durasi, provider, dan statusnya untuk pertanyaan ini. |
| [llm_ms](llm_ms.md) | - | Waktu pemrosesan LLM dalam milidetik, atau null bila tidak memanggil LLM. |
| [llm_provider](llm_provider.md) | - | Nama provider LLM yang memberikan jawaban atau string kosong bila tidak ada. |
| [LLM_REJECTED](LLM_REJECTED.md) | - | Konstanta nilai route ketika jawaban LLM ditolak validator sehingga data mentah ditampilkan. |
| [LLM_UNAVAILABLE](LLM_UNAVAILABLE.md) | - | Konstanta nilai route ketika LLM tidak merespons sehingga data mentah ditampilkan. |
| [NOT_FOUND](NOT_FOUND.md) | - | Konstanta nilai route ketika data yang ditanyakan tidak ditemukan. |
| [offer](offer.md) | - | Penawaran langkah lanjutan di akhir jawaban untuk dipicu oleh persetujuan singkat pada giliran berikutnya. |
| [project_code](project_code.md) | - | Kode proyek yang dibahas pada pertukaran tanya-jawab ini. |
| [question](question.md) | - | Teks pertanyaan yang diajukan kepada Secretary. |
| [REFUSED](REFUSED.md) | - | Konstanta nilai route ketika pertanyaan ditolak oleh pipeline Secretary. |
| [route](route.md) | - | Jalur pemrosesan yang menghasilkan jawaban berdasarkan pilihan ROUTES. |
| [ROUTES](ROUTES.md) | - | Daftar pilihan jalur pemrosesan jawaban Secretary untuk field route. |
| [session](session.md) | - | Relasi ke sesi ChatSession induk tempat tanya-jawab ini terjadi. |
| [sources](sources.md) | - | Daftar tautan halaman sumber data yang dirujuk oleh jawaban. |
| [TEMPLATE](TEMPLATE.md) | - | Konstanta nilai route untuk jawaban yang disusun dari template tanpa memanggil LLM. |
| [total_ms](total_ms.md) | - | Total waktu pemrosesan permintaan tanya-jawab hingga selesai dalam milidetik. |
| [UNCLEAR](UNCLEAR.md) | - | Konstanta nilai route ketika Secretary bertanya balik untuk memperjelas maksud penanya. |

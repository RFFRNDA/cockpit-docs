# Exchange

One question asked of the Secretary and what it answered. Append-only.

## Definition

- **Type:** Class
- **Namespace:** `secretary.models`
- **Bases:** `models.Model`

```python
class Exchange
```

## Remarks

A reply to the last answer's closed question (a yes to its offer, the project or material it asked for)
is read with the session's earlier rows (`pipeline._awaited`, `pipeline.history`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [answer](attributes/answer.md) | Teks jawaban yang diberikan oleh Secretary. |
| [asked_on](attributes/asked_on.md) | Kode proyek dari halaman tempat pertanyaan diajukan oleh pengguna. |
| [CHAT](attributes/CHAT.md) | Konstanta nilai route untuk jawaban obrolan ringan tanpa pembacaan data. |
| [created_at](attributes/created_at.md) | Waktu pencatatan baris tanya-jawab secara otomatis. |
| [flags](attributes/flags.md) | Daftar angka atau kode pada jawaban LLM yang tidak ditemukan di fakta sumber. |
| [intent](attributes/intent.md) | Nama intent pertanyaan yang terdeteksi oleh router Secretary. |
| [LLM](attributes/LLM.md) | Konstanta nilai route untuk jawaban LLM yang lolos validator. |
| [llm_calls](attributes/llm_calls.md) | Riwayat detail setiap panggilan LLM beserta jumlah token, durasi, provider, dan statusnya untuk pertanyaan ini. |
| [llm_ms](attributes/llm_ms.md) | Waktu pemrosesan LLM dalam milidetik, atau null bila tidak memanggil LLM. |
| [llm_provider](attributes/llm_provider.md) | Nama provider LLM yang memberikan jawaban atau string kosong bila tidak ada. |
| [LLM_REJECTED](attributes/LLM_REJECTED.md) | Konstanta nilai route ketika jawaban LLM ditolak validator sehingga data mentah ditampilkan. |
| [LLM_UNAVAILABLE](attributes/LLM_UNAVAILABLE.md) | Konstanta nilai route ketika LLM tidak merespons sehingga data mentah ditampilkan. |
| [NOT_FOUND](attributes/NOT_FOUND.md) | Konstanta nilai route ketika data yang ditanyakan tidak ditemukan. |
| [offer](attributes/offer.md) | Penawaran langkah lanjutan di akhir jawaban untuk dipicu oleh persetujuan singkat pada giliran berikutnya. |
| [project_code](attributes/project_code.md) | Kode proyek yang dibahas pada pertukaran tanya-jawab ini. |
| [question](attributes/question.md) | Teks pertanyaan yang diajukan kepada Secretary. |
| [REFUSED](attributes/REFUSED.md) | Konstanta nilai route ketika pertanyaan ditolak oleh pipeline Secretary. |
| [route](attributes/route.md) | Jalur pemrosesan yang menghasilkan jawaban berdasarkan pilihan ROUTES. |
| [ROUTES](attributes/ROUTES.md) | Daftar pilihan jalur pemrosesan jawaban Secretary untuk field route. |
| [session](attributes/session.md) | Relasi ke sesi ChatSession induk tempat tanya-jawab ini terjadi. |
| [sources](attributes/sources.md) | Daftar tautan halaman sumber data yang dirujuk oleh jawaban. |
| [TEMPLATE](attributes/TEMPLATE.md) | Konstanta nilai route untuk jawaban yang disusun dari template tanpa memanggil LLM. |
| [total_ms](attributes/total_ms.md) | Total waktu pemrosesan permintaan tanya-jawab hingga selesai dalam milidetik. |
| [UNCLEAR](attributes/UNCLEAR.md) | Konstanta nilai route ketika Secretary bertanya balik untuk memperjelas maksud penanya. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata Exchange dengan urutan bawaan terbaru lebih dulu. |

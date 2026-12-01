# agent_insight

## `agent_insight.models`

Insight yang sudah jadi, ditarik dari Agent Monitoring.

Cockpit tidak menghitung apa pun di sini. Agent Monitoring yang menjalankan
agent-nya ke LLM on-premise, menyimpan hasilnya, dan menyediakan feed; app ini
menyalin feed itu ke database Cockpit sendiri supaya layar di sini tidak
bergantung pada layanan seberang saat dibuka.

Arahnya tarik, bukan dorong. Yang punya database yang punya migrasinya, jadi
tidak ada layanan lain yang menulis ke tabel ini -- yang ada cuma command di
repo ini yang membacanya lewat HTTP.

**Riwayat itu tabelnya sendiri.** Satu run agent menulis satu baris insight baru
per proyek, tidak pernah menimpa yang kemarin. Jadi "insight kemarin begini,
hari ini begini" cukup dijawab dengan dua baris, dan yang terbaru per
(app_label, target) adalah keadaan sekarang. Aturan itu datang dari feed-nya
sendiri (`meta.aturan`), bukan tafsiran sini.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AgentInsight` | Satu insight tentang satu target, pada satu waktu. |
| `InsightPull` | Satu kali penarikan, berhasil maupun gagal. |

### `class agent_insight.models.AgentInsight`

```python
class AgentInsight
```

**Bases:** `models.Model`

Satu insight tentang satu target, pada satu waktu.

Amplopnya (app_label, target, summary, provider, waktu) sama untuk semua
agent selamanya. `body` bentuknya milik agent yang menulisnya: agent SCM
mengirim kesehatan, resume 4M+1, temuan, rekomendasi, dan perubahan sejak
laporan sebelumnya; agent berikutnya boleh mengirim bentuk lain tanpa
mengubah tabel ini.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `TARGET_ALL` | - | - |
| `app_label` | - | - |
| `body` | - | - |
| `created_at` | - | - |
| `cursor` | - | - |
| `kesehatan` | - | Warna yang sudah diputuskan di seberang, kalau agent-nya mengirimnya. |
| `model_name` | - | - |
| `provider` | - | - |
| `pulled_at` | - | - |
| `report_type` | - | - |
| `summary` | - | - |
| `target` | - | - |
| `target_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `as_of` | The row one agent wrote at `moment`, as another agent quotes it (target None: any target); None when no |
| `riwayat` | Insight sebelumnya untuk target yang sama, terbaru dulu. |
| `terbaru` | One agent's latest row for `target` (None: any target, as `as_of`), written at or before `before` when given: |
| `terbaru_per_target` | Keadaan sekarang: satu baris terbaru per (app_label, target). |

##### `as_of`

```python
def as_of(app_label, moment, target=None)
```

The row one agent wrote at `moment`, as another agent quotes it (target None: any target); None when no
row was written then, an older one being another reading. A minute's slack each side: the two sides write
the same moment with their own precision.

##### `riwayat`

```python
def riwayat(batas=10)
```

Insight sebelumnya untuk target yang sama, terbaru dulu.

##### `terbaru`

```python
def terbaru(app_label, target=None, before=None)
```

One agent's latest row for `target` (None: any target, as `as_of`), written at or before `before` when given:
the highest cursor, for the reason `terbaru_per_target` gives. None before the first one.

##### `terbaru_per_target`

```python
def terbaru_per_target(app_label=None)
```

Keadaan sekarang: satu baris terbaru per (app_label, target).

Kursor tertinggi, bukan `created_at` terbaru, dan bukan `DISTINCT ON`.
Kursornya naik searah dengan waktu terbit karena feed-nya append-only,
jadi dua-duanya menjawab sama -- tapi kursor unik sedangkan dua insight
bisa lahir pada detik yang sama. `DISTINCT ON` cuma ada di PostgreSQL,
dan suite di repo ini juga dijalankan di atas SQLite.

Disaring di database, bukan di Python: jumlah proyek boleh tumbuh tanpa
halamannya ikut melambat.

### `class agent_insight.models.InsightPull`

```python
class InsightPull
```

**Bases:** `models.Model`

Satu kali penarikan, berhasil maupun gagal.

Ada dua alasan tabel ini bukan kemewahan.

Pertama, **kursor tidak bisa diturunkan dari `AgentInsight`.** Baris yang
ditolak feed (laporannya sudah kena retensi di seberang) tetap memajukan
kursor tanpa meninggalkan insight; kalau kursornya dibaca dari `max(cursor)`
tabel insight, baris itu ditarik ulang tiap setengah jam selamanya.

Kedua, cron yang tidak jalan dan cron yang jalan lalu tidak menemukan apa-apa
terbaca sama di tabel insight: dua-duanya nol baris baru. Di sini keduanya
beda -- yang satu tidak punya baris sama sekali.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `GAGAL` | - | - |
| `SELESAI` | - | - |
| `STATUS` | - | - |
| `ended_at` | - | - |
| `error` | - | - |
| `excluded` | - | - |
| `fetched` | - | - |
| `from_cursor` | - | - |
| `source_reason` | - | - |
| `source_usable` | - | - |
| `started_at` | - | - |
| `status` | - | - |
| `stored` | - | - |
| `to_cursor` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `kursor_terakhir` | Kursor tertinggi yang pernah tuntas ditarik. |

##### `kursor_terakhir`

```python
def kursor_terakhir() -> int
```

Kursor tertinggi yang pernah tuntas ditarik.

Nol kalau belum pernah ada penarikan yang selesai, dan nol itu memang
artinya "tarik dari awal". Baris `gagal` sengaja tidak ikut dihitung:
penarikan yang putus di tengah halaman tidak boleh memajukan kursor,
atau baris yang belum sempat disimpan terlewat diam-diam.

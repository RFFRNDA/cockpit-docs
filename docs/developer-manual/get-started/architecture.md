# Arsitektur & Modul

Proyek Django `ship_monitor` terdiri dari sekumpulan *Django app* yang masing-masing menangani domain fungsional tertentu. Berikut pengelompokan modul Cockpit berdasarkan domain bisnis dan infrastrukturnya, lengkap dengan tautan langsung ke halaman **Scripting API**.

## 1. Inti & Autentikasi

| App | Fungsi Utama |
|---|---|
| [`ship_monitor`](../../reference/ship_monitor/index.md) | Konfigurasi utama Django (`settings.py`, `urls.py`, `wsgi.py`), navigasi, dan *landing page* |
| [`custom_auth`](../../reference/custom_auth/index.md) | Manajemen pengguna (`CustomUser`), *role & permissions*, serta autentikasi 2FA / OTP |
| [`audit`](../../reference/audit/index.md) | Pencatatan jejak audit (*audit trail*) berbasis `django-auditlog` |
| [`token_manager`](../../reference/token_manager/index.md) | Pengelolaan token layanan dan kunci integrasi API pengguna |

## 2. Monitoring Kapal & Proyek

| App | Fungsi Utama |
|---|---|
| [`monitoring`](../../reference/monitoring/index.md) | Pelacakan progres konstruksi fisik dan status *engineering* proyek & komponen kapal (`ShipElement`, `ProgressReport`, `ProcessStage`) |
| [`pinishi`](../../reference/pinishi/index.md) | Penjadwalan proyek, *Gantt chart*, *purchasing plan*, kendala (*5W2H*), dan *S-Curve* lini kapal Phinisi |
| [`localization`](../../reference/localization/index.md) | Pelacakan transfer teknologi (ToT), audit kapasitas galangan lokal, TKDN, dan pertukaran dokumen |
| [`ceo_direction`](../../reference/ceo_direction/index.md) | Tampilan metrik strategis untuk manajemen eksekutif serta arahan & tanggapan CEO (`StrategicDirection`, `CeoComment`) |
| [`executive`](../../reference/executive/index.md) | Dashboard dan ringkasan eksekutif lintas modul |
| [`national_consolidator`](../../reference/national_consolidator/index.md) | Agregasi status proyek dan *milestone* pembangunan kapal lintas wilayah dan prioritas |
| [`import_monitoring`](../../reference/import_monitoring/index.md) | Pemantauan proses dan status barang impor |
| [`shipfund`](../../reference/shipfund/index.md) | Pengelolaan pendanaan dan transaksi terkait proyek kapal |

## 3. Keuangan, Anggaran & Risiko

| App | Fungsi Utama |
|---|---|
| [`finance`](../../reference/finance/index.md) | Pemantauan arus kas (*cash flow*) harian berdasarkan *cost center* dan *revenue center* |
| [`project_finance`](../../reference/project_finance/index.md) | Pengendalian biaya, *Work Breakdown Structure* (WBS), dan *Earned Value Management* (EVM: SPI/CPI) |
| [`account_payable`](../../reference/account_payable/index.md) | Pengelolaan utang usaha, termin, dan *payment proposal* |
| [`account_receivable`](../../reference/account_receivable/index.md) | Pengelolaan piutang usaha dan penagihan |
| [`budget_cash`](../../reference/budget_cash/index.md) | Perencanaan anggaran dan proyeksi kas |
| [`gl_analytics`](../../reference/gl_analytics/index.md) | Analitik buku besar (*General Ledger*) |
| [`currency`](../../reference/currency/index.md) | Pengelolaan mata uang dan kurs |
| [`escrow`](../../reference/escrow/index.md) | Pengelolaan rekening penampungan (*escrow*) |
| [`financing_partner`](../../reference/financing_partner/index.md) | Pengelolaan mitra pembiayaan dan fasilitas kredit |
| [`payment_gateway`](../../reference/payment_gateway/index.md) | Integrasi gerbang pembayaran dan fasilitas |
| [`price_reference`](../../reference/price_reference/index.md) | Referensi harga komponen dan sinkronisasi data harga |
| [`risk_engine`](../../reference/risk_engine/index.md) | Penilaian dan riwayat peringkat risiko |
| [`fraud_detection`](../../reference/fraud_detection/index.md) | Deteksi anomali dan potensi *fraud* |
| [`investment_marketplace`](../../reference/investment_marketplace/index.md), [`investment_portfolio`](../../reference/investment_portfolio/index.md), [`investor_relation`](../../reference/investor_relation/index.md) | Pengelolaan portofolio investasi, *marketplace*, dan relasi investor |

## 4. Supply Chain, HCM & Operasional

| App | Fungsi Utama |
|---|---|
| [`scm`](../../reference/scm/index.md) | *Supply Chain Management*: katalog material, vendor, *bidding*, negosiasi harga, dan *lead time* |
| [`warehouse`](../../reference/warehouse/index.md) | Pengelolaan gudang dan stok material |
| [`hcm_system`](../../reference/hcm_system/index.md) | Struktur organisasi *Superordinate–Subordinate*, kriteria kinerja, dan penilaian karyawan (`Staff`, `Assessment`) |
| [`marketing`](../../reference/marketing/index.md) | Pemantauan aktivitas pemasaran dan laporan *Board of Directors* |
| [`mro`](../../reference/mro/index.md) | *Maintenance, Repair, and Overhaul* |
| [`agile`](../../reference/agile/index.md) | Papan kerja, *sprint/kanban*, dan sinkronisasi *task* dengan GitLab |

## 5. AI, Dokumen & Integrasi

| App | Fungsi Utama |
|---|---|
| [`ai_core`](../../reference/ai_core/index.md) | Layanan inti AI dan pemrosesan model |
| [`agent_insight`](../../reference/agent_insight/index.md) | Analitik dan *insight* berbasis agen AI |
| `doc_repository` | Repositori dokumen dan pencarian hibrida (*semantic* + kata kunci) |
| [`secretary`](../../reference/secretary/index.md) | Asisten percakapan dan pengelolaan sesi chat |
| [`integration`](../../reference/integration/index.md) | Integrasi data antar sistem eksternal / ERP |
| [`inbox`](../../reference/inbox/index.md) | Pusat pesan dan notifikasi internal |
| [`media_monitoring`](../../reference/media_monitoring/index.md) | Pemantauan berita dan media |

!!! tip "Menautkan ke Scripting API (Cross-Link)"
    Setiap nama *app*, *class*, atau *method* di Developer Manual dapat ditautkan langsung ke halaman referensinya di tab **Scripting API**, misalnya:
    ```markdown
    Lihat modul [`monitoring`](../../reference/monitoring/index.md) atau [`pinishi`](../../reference/pinishi/index.md) pada Scripting API.
    ```

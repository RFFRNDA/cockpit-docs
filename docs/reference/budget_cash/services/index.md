# budget_cash.services

Rumus Budget and Cash, dan sambungannya ke Cash Flow dan AP. Tidak ada yang ditulis ke database.

## Definition

- **Type:** Module
- **Module:** Budget Cash
- **Namespace:** `budget_cash.services`

## Remarks

RUMUS (`md_files/budget-cash-project.md` §5)
---------------------------------------------

* Current budget (CB) = IPP + addition + switched.
* Headroom = CB - committed. Negatif = komitmen melewati anggaran.
* ETC = max(CB - actual, committed - actual); EAC = actual + ETC. Di irisan ini EAC
  adalah **batas bawah**: ia sama dengan CB kecuali komitmen sudah melewatinya.
  Prakiraan sungguhan butuh ETC dari PM dan kurva-S, yang belum ada.
* Ramalan akhir per baris IPP (`AccountRow.forecast`): semua PO yang disetujui ditambah
  berat material yang masih kurang dikali harga beli per ton sejauh ini. Rumus dan
  asal angkanya di `budget_cash/materials.py`.
* Wadah unallocated tidak punya CB, jadi tidak ikut EAC maupun headroom proyek;
  ia ditampilkan terpisah. Dokumennya milik control account yang belum diketahui,
  dan menjumlahkannya ke EAC bisa menghitung dua kali budget yang sama.

SAMBUNGAN KE MODUL LAIN, TANPA MENARIK ERP LAGI
------------------------------------------------

* Kas aktual dan rencana kas yang diketik Treasury: `finance.CashFlowEntry`. Kas
  keluar milik proyek lewat `cost_centre`, kas masuk lewat `revenue_centre`
  (`md_files/etl-cashflow-pemetaan.md`).
* Rencana kas keluar dari hutang yang sudah dicatat: `APEntry.unpaid_by_day`, yaitu
  sisa yang belum dibayar pada tanggal jatuh tempo cicilannya.
* Proyek di Cash Flow dan AP dikenali lewat **kode** proyek dari kolom Reference
  pembayaran, sedangkan biaya di sini lewat `project_id` dokumen. Keduanya bisa
  berselisih; dibandingkan apa adanya, tidak disamakan.

## Classes

| Class | Description |
| :--- | :--- |
| [AccountRow](classes/AccountRow/index.md) | Dataclass ringkasan anggaran, komitmen, realisasi, headroom, EAC, dan data material untuk satu `ControlAccount`. |
| [CashMonth](classes/CashMonth/index.md) | Dataclass ringkasan arus kas aktual, rencana, utang AP jatuh tempo, dan posisi kas bersih untuk satu bulan. |
| [CashPicture](classes/CashPicture/index.md) | Dataclass gambaran posisi kas proyek beserta deret bulanan `CashMonth`, AP terbuka, dan titik kas terendah proyeksi. |
| [FieldFill](classes/FieldFill/index.md) | Dataclass ringkasan tingkat keterisian satu kolom WBS di ERP terhadap jumlah total node. |
| [IppWbsLine](classes/IppWbsLine/index.md) | Dataclass satu baris IPP pada tab WBS beserta anggaran saat ini dan daftar kesenjangan data WBS-nya. |
| [PlanColumn](classes/PlanColumn/index.md) | One column of the monthly material plan: the months from `first` to `last`, or the undated. |
| [ProjectFigures](classes/ProjectFigures/index.md) | Dataclass agregat seluruh angka biaya, anggaran, kelompok WBS, dan kebutuhan material satu proyek. |
| [StageGroup](classes/StageGroup/index.md) | The materials not yet all received at one procurement step, as `(AccountRow, MaterialNeed)`. |
| [WbsFill](classes/WbsFill/index.md) | Dataclass rekap keterisian seluruh kolom WBS (`fields`) terhadap total node (`total`). |
| [WbsGroup](classes/WbsGroup/index.md) | Dataclass pengelompokan baris `AccountRow` berdasarkan satu node WBS beserta agregat anggaran dan progresnya. |
| [WbsPicture](classes/WbsPicture/index.md) | Dataclass gambaran keterisian data WBS untuk baris IPP dan seluruh node proyek beserta daftar baris yang memiliki celah data. |

## Functions

| Function | Description |
| :--- | :--- |
| [ap_due_by_month](functions/ap_due_by_month.md) | `({month: IDR}, unpaid total, open AP count, APs skipped for lack of a rate)` for one project code. |
| [cash_flows_by_project](functions/cash_flows_by_project.md) | `{(direction, lower-case code): [(date, amount, currency, is_actual, updated)]}` for these project codes. |
| [cash_picture](functions/cash_picture.md) | `cash_flows` is `cash_flows_by_project` of the codes of the projects a page draws, read once for all of them. |
| [current_budget](functions/current_budget.md) | Menghitung current budget sebagai penjumlahan `ipp`, `addition`, dan `switched`. |
| [eac_floor](functions/eac_floor.md) | Menghitung batas bawah EAC sebagai `actual` ditambah nilai terbesar antara sisa anggaran atau sisa komitmen terbuka. |
| [pct](functions/pct.md) | Menghitung persentase `part` terhadap `whole` dengan pembulatan satu desimal, atau `None` jika `whole` nol. |
| [project_figures](functions/project_figures.md) | Menyusun `ProjectFigures` lengkap satu proyek dari data `ControlAccount`, `ControlAccountMonth`, `MaterialNeed`, dan lead time WBS. |
| [projects_with_accounts](functions/projects_with_accounts.md) | Mengembalikan queryset `pinishi.Project` yang memiliki minimal satu `ControlAccount`, terurut berdasarkan `code`. |
| [wbs_gaps](functions/wbs_gaps.md) | The judgements an IPP line's WBS node cannot support yet, in the order the tab lists them. |
| [wbs_picture](functions/wbs_picture.md) | How much of the project's WBS is filled in the ERP, as the last WBS sync stored it, and what each IPP line cannot be judged on because of it. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [FORECAST_MONTHS](attributes/FORECAST_MONTHS.md) | Jumlah bulan rencana kas ke depan (`3`) yang ditampilkan dan diperiksa potensi saldo negatifnya. |
| [GAP_LATE](attributes/GAP_LATE.md) | Label kesenjangan WBS `'keterlambatan'` saat node yang sudah waktunya mulai belum memiliki `actual_start`. |
| [GAP_PROGRESS](attributes/GAP_PROGRESS.md) | Label kesenjangan WBS `'progres vs biaya'` saat node belum memiliki persentase progres (`progress_pct`). |
| [GAP_TIMING](attributes/GAP_TIMING.md) | Label kesenjangan WBS `'timing pekerjaan'` saat node belum memiliki tanggal rencana mulai dan selesai yang bervariasi. |
| [UNALLOCATED_ALERT_PCT](attributes/UNALLOCATED_ALERT_PCT.md) | Ambang batas persentase komitmen unallocated (`Decimal('10')`) untuk memicu peringatan pada ringkasan proyek. |
| [WBS_FIELDS](attributes/WBS_FIELDS.md) | Tuple definisi enam kolom WBS (`key`, `label`, filter `Q`) yang dievaluasi keterisiannya untuk jadwal dan progres. |
| [ZERO](attributes/ZERO.md) | Konstanta `Decimal('0.00')` sebagai nilai awal penjumlahan dan angka dasar layanan Budget and Cash. |

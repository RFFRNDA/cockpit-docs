# budget_cash.models

Control account proyek beserta komitmen dan realisasinya per bulan.

## Definition

- **Type:** Module
- **Module:** Budget Cash
- **Namespace:** `budget_cash.models`

## Remarks

Rancangan lengkapnya di `md_files/budget-cash-project.md`. Yang disimpan di sini
cuma yang tidak bisa dihitung ulang dari model lain di Cockpit: baris IPP dari
ERP (identitas dan nilai anggarannya) dan agregat bulanan dokumen pembelian yang
dibebankan ke sana. Dokumen per baris (PO, vendor bill) **tidak** disalin; repo
ini tidak menyimpan mirror tabel ERP (`md_files/data_integration.md`).

Current budget, headroom, dan EAC tidak punya kolom: semuanya turunan dari angka
di bawah dan dihitung di `budget_cash/services.py`, supaya tidak ada kolom turunan
yang basi.

## Classes

| Class | Description |
| :--- | :--- |
| [ControlAccount](classes/ControlAccount/index.md) | Satu baris IPP (`budget_lines`) di budget aktif, atau wadah dokumen yang belum terpetakan. |
| [ControlAccountMonth](classes/ControlAccountMonth/index.md) | Komitmen dan realisasi satu control account dalam satu bulan (WIB). |
| [MaterialNeed](classes/MaterialNeed/index.md) | One material of an IPP line's material take-off (MTO), against what has been ordered and received for it. |

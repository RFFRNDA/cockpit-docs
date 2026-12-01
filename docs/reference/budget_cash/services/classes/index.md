# Classes (budget_cash.services)

| Class | Description |
| :--- | :--- |
| [AccountRow](AccountRow/index.md) | Dataclass ringkasan anggaran, komitmen, realisasi, headroom, EAC, dan data material untuk satu `ControlAccount`. |
| [CashMonth](CashMonth/index.md) | Dataclass ringkasan arus kas aktual, rencana, utang AP jatuh tempo, dan posisi kas bersih untuk satu bulan. |
| [CashPicture](CashPicture/index.md) | Dataclass gambaran posisi kas proyek beserta deret bulanan `CashMonth`, AP terbuka, dan titik kas terendah proyeksi. |
| [FieldFill](FieldFill/index.md) | Dataclass ringkasan tingkat keterisian satu kolom WBS di ERP terhadap jumlah total node. |
| [IppWbsLine](IppWbsLine/index.md) | Dataclass satu baris IPP pada tab WBS beserta anggaran saat ini dan daftar kesenjangan data WBS-nya. |
| [PlanColumn](PlanColumn/index.md) | One column of the monthly material plan: the months from `first` to `last`, or the undated. |
| [ProjectFigures](ProjectFigures/index.md) | Dataclass agregat seluruh angka biaya, anggaran, kelompok WBS, dan kebutuhan material satu proyek. |
| [StageGroup](StageGroup/index.md) | The materials not yet all received at one procurement step, as `(AccountRow, MaterialNeed)`. |
| [WbsFill](WbsFill/index.md) | Dataclass rekap keterisian seluruh kolom WBS (`fields`) terhadap total node (`total`). |
| [WbsGroup](WbsGroup/index.md) | Dataclass pengelompokan baris `AccountRow` berdasarkan satu node WBS beserta agregat anggaran dan progresnya. |
| [WbsPicture](WbsPicture/index.md) | Dataclass gambaran keterisian data WBS untuk baris IPP dan seluruh node proyek beserta daftar baris yang memiliki celah data. |

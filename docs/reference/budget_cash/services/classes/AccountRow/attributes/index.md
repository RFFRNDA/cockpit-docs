# Attributes (AccountRow)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [account](account.md) | `ControlAccount` | Instance `ControlAccount` yang diwakili oleh baris ringkasan ini. |
| [actual](actual.md) | `Decimal` | Total realisasi biaya (vendor bill ter-posting) dalam IDR untuk akun kontrol ini. |
| [cb](cb.md) | `Decimal \| None` | Current budget baris IPP dalam IDR, atau `None` untuk wadah unallocated. |
| [committed](committed.md) | `Decimal` | Total komitmen PO yang disetujui dalam IDR untuk akun kontrol ini. |
| [eac](eac.md) | `Decimal \| None` | Batas bawah Estimate at Completion dalam IDR, atau `None` untuk wadah unallocated. |
| [etc](etc.md) | `Decimal \| None` | Cost to end: what the line is still expected to cost, on top of what was billed. |
| [forecast](forecast.md) | `Decimal \| None` | Property yang mengembalikan ramalan biaya akhir material dari `materials.forecast`, atau `None` jika tidak ada data material. |
| [forecast_over](forecast_over.md) | `bool` | Property boolean yang bernilai `True` jika selisih ramalan material melampaui anggaran (`forecast_gap > 0`). |
| [headroom](headroom.md) | `Decimal \| None` | Sisa anggaran (`cb - committed`) dalam IDR, atau `None` untuk wadah unallocated. |
| [materials](materials.md) | `object` | Objek `MaterialPicture` milik akun kontrol ini bila memiliki data MTO, atau `None`. |
| [overcommitted](overcommitted.md) | `bool` | Property boolean yang bernilai `True` jika nilai `headroom` negatif. |

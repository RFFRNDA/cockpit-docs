# Attributes (WbsGroup)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual](actual.md) | - | Total realisasi biaya seluruh baris dalam kelompok WBS ini dalam IDR. |
| [cb](cb.md) | - | Total current budget baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [code](code.md) | `str` | Kode WBS kelompok atau ID fallback jika node WBS belum tersinkronisasi. |
| [committed](committed.md) | - | Total komitmen PO seluruh baris dalam kelompok WBS ini dalam IDR. |
| [eac](eac.md) | - | Total batas bawah EAC baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [earned](earned.md) | - | The current budget times the WBS progress: the value of the work done so far. |
| [etc](etc.md) | - | Total Estimate to Complete baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [has_actuals](has_actuals.md) | - | Property boolean yang bernilai `True` jika `node` memiliki minimal satu nilai aktual, jam kerja, atau progres. |
| [headroom](headroom.md) | - | Total sisa anggaran (`headroom`) baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [line_count](line_count.md) | - | Jumlah baris IPP resmi (non-unallocated) di dalam kelompok WBS ini. |
| [material_cb](material_cb.md) | - | Total current budget baris-baris material di dalam kelompok WBS ini. |
| [material_rows](material_rows.md) | - | Daftar `AccountRow` dalam kelompok WBS ini yang memiliki data kebutuhan material. |
| [name](name.md) | `str` | Nama pekerjaan WBS atau penanda jika node WBS belum dimuat. |
| [needs_attention](needs_attention.md) | - | Property boolean yang bernilai `True` jika ada baris yang overcommitted atau berstatus unallocated. |
| [node](node.md) | `object` | Objek `WBSNode` hasil sinkronisasi untuk kelompok ini, atau `None` jika belum ada. |
| [planned_by_month](planned_by_month.md) | - | Agregat nilai rencana kebutuhan material per bulan untuk seluruh baris material di kelompok WBS ini. |
| [planned_total](planned_total.md) | - | Total nilai rupiah rencana kebutuhan material pada kelompok WBS ini. |
| [rows](rows.md) | `list[AccountRow]` | Daftar objek `AccountRow` yang termasuk dalam kelompok WBS ini. |

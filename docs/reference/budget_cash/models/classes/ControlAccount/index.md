# ControlAccount

Satu baris IPP (`budget_lines`) di budget aktif, atau wadah dokumen yang belum terpetakan.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.models`
- **Bases:** `models.Model`

```python
class ControlAccount
```

## Remarks

Satu baris IPP di ERP berisi satu pekerjaan WBS dengan satu pos biaya, jadi
baris itu yang jadi unit kontrol. Dokumen yang tidak bisa ditempelkan ke baris
IPP mana pun tidak dibagi ke baris lain: ia ditampung di wadah `unallocated_wbs`
(punya WBS, tapi WBS itu punya lebih dari satu baris IPP atau tidak punya sama
sekali) atau `unallocated_project` (tanpa WBS). Membaginya prorata akan
mengubah angka overrun baris lain, dan itu keputusan Project Control.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [addition_idr](attributes/addition_idr.md) | DecimalField nilai penyesuaian penambahan anggaran baris IPP pada versi aktif dalam IDR. |
| [code](attributes/code.md) | CharField opsional kode baris IPP dari ERP. |
| [description](attributes/description.md) | CharField opsional uraian baris IPP dari ERP. |
| [erp_budget_id](attributes/erp_budget_id.md) | BigIntegerField opsional ID versi budget induk di ERP. |
| [erp_budget_line_id](attributes/erp_budget_line_id.md) | BigIntegerField opsional ID baris IPP (`budget_lines`) di ERP (kosong untuk wadah unallocated). |
| [erp_used_idr](attributes/erp_used_idr.md) | DecimalField nilai terpakai versi ERP untuk baris IPP dalam IDR. |
| [erp_wbs_id](attributes/erp_wbs_id.md) | BigIntegerField opsional ID node WBS (`project_task.id`) di ERP yang tertaut dengan akun kontrol ini. |
| [ipp_idr](attributes/ipp_idr.md) | DecimalField nilai anggaran awal IPP pada versi aktif dalam IDR. |
| [is_sample](attributes/is_sample.md) | Sits on a WBS node a seeder made (`seed_budget_cash_demo`): no ERP record behind it to read. |
| [is_unallocated](attributes/is_unallocated.md) | Property boolean yang bernilai `True` bila akun kontrol bukan baris IPP resmi (`kind != KIND_IPP_LINE`). |
| [kind](attributes/kind.md) | CharField pilihan jenis akun kontrol (`ipp_line`, `unallocated_wbs`, atau `unallocated_project`). |
| [KIND_CHOICES](attributes/KIND_CHOICES.md) | Daftar tuple pilihan `(kode, label)` jenis akun kontrol pada `ControlAccount`. |
| [KIND_IPP_LINE](attributes/KIND_IPP_LINE.md) | Konstanta `'ipp_line'` untuk akun kontrol yang mewakili satu baris IPP resmi. |
| [KIND_UNALLOCATED_PROJECT](attributes/KIND_UNALLOCATED_PROJECT.md) | Konstanta `'unallocated_project'` untuk wadah dokumen proyek tanpa WBS. |
| [KIND_UNALLOCATED_WBS](attributes/KIND_UNALLOCATED_WBS.md) | Konstanta `'unallocated_wbs'` untuk wadah dokumen ber-WBS yang belum terpetakan ke satu baris IPP. |
| [label](attributes/label.md) | Property yang membentuk label tampilan akun kontrol dari keterangan, WBS, atau jenis wadah unallocated-nya. |
| [objects](attributes/objects.md) | Manager default `ControlAccount` berbasis `GuardedQuerySet`. |
| [project](attributes/project.md) | ForeignKey (`CASCADE`) ke `pinishi.Project` pemilik akun kontrol ini. |
| [switched_idr](attributes/switched_idr.md) | DecimalField nilai pergeseran anggaran (`switched`) baris IPP pada versi aktif dalam IDR. |
| [synced_at](attributes/synced_at.md) | DateTimeField (`auto_now=True`) waktu sinkronisasi terakhir baris `ControlAccount`. |

## Methods

| Method | Description |
| :--- | :--- |
| [attach_wbs_nodes](methods/attach_wbs_nodes.md) | Fill `wbs_node` of `accounts`, all of project `project_id`, from one query. |
| [wbs_node](methods/wbs_node.md) | The WBS node of this project whose ERP id is `erp_wbs_id`, or None until the WBS sync brought it. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint per jenis akun kontrol, check constraint konsistensi `kind`, dan urutan default. |

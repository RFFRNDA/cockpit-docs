# SCMProjectRequirement

NEW LINKAGE MODEL: Connects structural components to be prepared for the project by dynamically bridging pinishi.Project, pinishi.TaskRegister, and scm.MaterialCatalog.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class SCMProjectRequirement
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [component](attributes/component.md) | Relasi ForeignKey ke komponen `MaterialCatalog` yang dibutuhkan proyek. |
| [dynamic_order_deadline](attributes/dynamic_order_deadline.md) | Calculates the exact date a PO must be placed based on the selected vendor's lead time and the target engineering schedule. |
| [lead_time_drift_warning](attributes/lead_time_drift_warning.md) | True if the current date is past or equal to the dynamic_order_deadline. |
| [project](attributes/project.md) | Relasi ForeignKey ke `pinishi.Project` pemilik kebutuhan material. |
| [purchasing_plan_track](attributes/purchasing_plan_track.md) | Relasi OneToOneField opsional ke baris `pinishi.PurchasingPlan` terkait. |
| [quantity_required](attributes/quantity_required.md) | Jumlah kebutuhan komponen pada alokasi proyek terkait. |
| [selected_vendor_route](attributes/selected_vendor_route.md) | Relasi ForeignKey opsional ke rute `VendorCandidateMatrix` yang dipilih yard. |
| [status](attributes/status.md) | Status alur pengadaan kebutuhan material sesuai `STATUS_CHOICES`. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status tahapan pengadaan untuk `SCMProjectRequirement`. |
| [target_arrival_date](attributes/target_arrival_date.md) | Tanggal target kedatangan material di galangan. |
| [wbs_task](attributes/wbs_task.md) | Relasi ForeignKey opsional ke `pinishi.TaskRegister` yang membutuhkan komponen ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | The task, plan and route must belong to this requirement's project and component. |
| [save](methods/save.md) | Mengisi `target_arrival_date` dari `wbs_task` atau `purchasing_plan_track` jika kosong, lalu memanggil `full_clean()` sebelum menyimpan. |
| [selected_bids](methods/selected_bids.md) | Bids from the vendor of the selected route, the one record of which vendor was chosen. |

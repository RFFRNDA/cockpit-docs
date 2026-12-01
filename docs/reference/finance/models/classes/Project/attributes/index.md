# Attributes (Project)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | - | CharField kode unik proyek sebagaimana tercatat di ERP. |
| [is_active](is_active.md) | - | BooleanField nullable penanda status aktif proyek di ERP (`project_project.active`). |
| [is_main_project](is_main_project.md) | - | BooleanField keputusan Treasury yang menandai proyek termasuk daftar proyek utama. |
| [name](name.md) | - | TextField opsional nama proyek yang disinkronkan dari ERP. |
| [objects](objects.md) | - | Manager default `Project` berbasis `GuardedQuerySet`. |
| [schedule_end](schedule_end.md) | - | DateField opsional tanggal akhir jadwal proyek dari ERP (`ks_project_end`). |
| [schedule_start](schedule_start.md) | - | DateField opsional tanggal mulai jadwal proyek dari ERP (`ks_project_start`). |
| [segment](segment.md) | - | IntegerField opsional ID segmen produk proyek dari ERP (`product_kind_id`). |
| [state](state.md) | - | CharField opsional status siklus proyek di ERP (`project_project.state`). |
| [synced_at](synced_at.md) | - | DateTimeField (`auto_now=True`) waktu sinkronisasi terakhir data proyek dari ERP. |

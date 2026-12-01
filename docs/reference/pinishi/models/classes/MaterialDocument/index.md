# MaterialDocument

Dokumen pendukung yang menempel ke satu batch material.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `FileNamesMixin`, `models.Model`

```python
class MaterialDocument
```

## Remarks

Terpisah dari `RelatedDocument`, yang menempel langsung ke project dan
dipakai tab MoM. Tab Documents tingkat project membaca lewat`purchasing_plan__project`, bukan lewat FK project langsung -- supaya
dokumen tidak pernah lepas dari material yang mengunggahnya, dan daftar
tingkat project tinggal agregat dari FK ini.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu unggah dokumen yang diisi otomatis saat baris dibuat. |
| [file](attributes/file.md) | Berkas dokumen material yang diunggah ke folder `pinishi_material_documents/` dengan validasi dokumen proyek. |
| [process_type](attributes/process_type.md) | Tahap `BusinessProcess` opsional tempat dokumen material ini diarsipkan. |
| [project](attributes/project.md) | Properti yang mengembalikan objek `Project` pemilik batch `purchasing_plan`. |
| [purchasing_plan](attributes/purchasing_plan.md) | FK ke batch `PurchasingPlan` yang memiliki dokumen ini. |
| [summary](attributes/summary.md) | Ringkasan atau keterangan teks dokumen material. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir dokumen yang diisi otomatis saat disimpan. |
| [uploaded_by](attributes/uploaded_by.md) | FK opsional ke akun pengguna yang mengunggah dokumen. |
| [wa_message_id](attributes/wa_message_id.md) | ID unik pesan WhatsApp asal dokumen, atau NULL jika diunggah langsung di Cockpit. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan dokumen material dari yang paling baru dibuat. |

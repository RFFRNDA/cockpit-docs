# CenterData

One center: a KPB, the placeholder center, or a code an Excel file named.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class CenterData
```

## Remarks

The ETL writes a KPB (an ERP cost center) or the placeholder here, never a
project: a project is `Project`, named by the project columns of the entry.
A file imported from Excel keeps whatever code its center columns hold.

**Dulu tiga model.** `CostCenter` dan `RevenueCenter` berdiri sendiri-sendiri
di sebelah tabel ini, keduanya menunjuk baris ini lewat FK bernama ``name``,
dan keduanya field-per-field identik: ``code``, ``description``, dan empat
member yang sama persis. Yang membedakan cost dari revenue tidak pernah
sifat center-nya, melainkan **perannya di sebuah `CashFlowEntry`** -- dan
peran itu sudah diwakili dua kolom FK di entri, bukan oleh dua tabel.

Empat hal yang hilang bersama pemisahan itu:

* Satu master bisa punya lebih dari satu baris di sisi yang sama -- tidak ada
  unique constraint yang menahannya -- sehingga entri yang menunjuk kembaran
  tidak terlihat oleh query yang menyaring lewat baris yang satunya.
* Kode center hidup di dua tempat, dan yang di sisi sering kosong sementara
  masternya punya. Setiap pembacaan karena itu harus tahu urutan pinjamnya.
* Setiap lapisan menuliskan ulang "dua sisi, aturan yang sama" sebagai
  kamus berparameter: `CENTER_SIDES` di ETL, `CENTER_KINDS` di view,
  `CENTER_DATA_SIDES` di laman center.
* Form Create/Edit-nya menyunting sisi, bukan center, sehingga kolom ``name``
  yang terbaca sebagai nama sebenarnya menuntut primary key master.

Yang tersisa dari pemisahan itu cuma nama kolom di `CashFlowEntry` --
``cost_centre`` dan ``revenue_centre`` -- dan itu memang harus tinggal:
keduanya menyatakan peran baris itu, bukan tabel yang berbeda.

**Identitasnya ``code``, dan sebelum migrasi 0021 bukan.** ``unique`` dulu
duduk di ``name``, dan itu tidak pernah benar-benar dipilih: model asal
tabel ini lahir dengan ``name`` sebagai satu-satunya kolom teks yang wajib,
lalu kelasnya diganti nama jadi `CenterData` di tempat, dan constraint-nya
ikut. Akibatnya setiap jalur yang harus mencari center lewat kodenya
terpaksa menyimpan **kode** ke kolom ``name``, nama proyek yang sebenarnya
terdorong ke ``description``, dan empat fungsi di modul ini ada semata-mata
untuk membatalkan pertukaran itu saat menggambar.

Kodelah identitas yang benar. Di ERP kode tidak berubah sedangkan
namanya sering diedit, dan `Project` di berkas ini sudah lebih dulu
berbentuk begitu: ``code`` unique, ``name`` keterangan yang boleh apa saja.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | CharField kode unik center dalam bentuk kanonik huruf kecil. |
| [description](attributes/description.md) | TextField opsional keterangan tambahan untuk center. |
| [display_code](attributes/display_code.md) | Lihat :func:`displayed_code`. |
| [display_description](attributes/display_description.md) | Keterangan apa adanya. |
| [display_name](attributes/display_name.md) | Lihat :func:`_named`. |
| [is_main_project](attributes/is_main_project.md) | BooleanField penanda legacy proyek utama pada `CenterData` (default `False`). |
| [name](attributes/name.md) | CharField opsional nama tampilan center. |
| [objects](attributes/objects.md) | Manager default `CenterData` berbasis `GuardedQuerySet`. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Simpan dengan ``code`` dalam bentuk kanonik. |

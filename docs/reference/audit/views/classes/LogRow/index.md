# LogRow

Satu baris log yang sudah siap dicetak.

## Definition

- **Type:** Class
- **Namespace:** `audit.views`
- **Bases:** `NamedTuple`

```python
class LogRow
```

## Remarks

Template tidak bisa membandingkan `action` sebuah baris dengan
``LogEntry.Action.ACCESS`` -- bahasa templatenya sengaja tidak punya
konstanta -- jadi bedanya diputuskan di sini dan yang menyeberang cuma
hasilnya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [access_query](attributes/access_query.md) | String query parameter saat berkas diunduh pada baris aksi ACCESS, atau string kosong untuk aksi lainnya. |
| [action_slug](attributes/action_slug.md) | Slug nama aksi non-terjemahan dari ACTION_SLUG untuk membentuk kelas CSS badge pada tampilan log. |
| [changes](attributes/changes.md) | Daftar tuple (nama_field, nilai_lama, nilai_baru) berisi ringkasan perubahan field, atau daftar kosong untuk baris unduhan. |
| [entry](attributes/entry.md) | Objek auditlog.models.LogEntry asli yang menjadi sumber baris log ini. |
| [is_system](attributes/is_system.md) | Flag boolean yang bernilai True apabila perubahan berasal dari sistem tanpa aktor (who bernilai 'System'). |
| [notes](attributes/notes.md) | Daftar tuple (label, teks) berisi catatan tambahan yang dirakit dari additional_data berdasarkan NOTE_LABELS. |
| [who](attributes/who.md) | Nama pelaku aksi yang siap dicetak dari actor atau actor_email, atau 'System' bila tidak ada aktor. |

# Attributes (SettingChange)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actor](actor.md) | - | ForeignKey (`PROTECT`) ke model user yang mengubah pengaturan aturan atau daftar akun sensitif. |
| [after](after.md) | - | CharField opsional nilai pengaturan atau status sensitivitas sesudah perubahan. |
| [before](before.md) | - | CharField opsional nilai pengaturan atau status sensitivitas sebelum perubahan. |
| [created_at](created_at.md) | - | DateTimeField (`auto_now_add=True`) waktu pencatatan perubahan pengaturan. |
| [note](note.md) | - | TextField opsional catatan alasan perubahan pengaturan. |
| [rule_key](rule_key.md) | - | CharField terindeks kunci aturan deteksi yang pengaturannya diubah. |
| [subject](subject.md) | - | CharField nama parameter aturan atau akun yang mengalami perubahan. |

# Attributes (AlertEvent)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actor](actor.md) | - | ForeignKey opsional (`PROTECT`) ke model user pengambil keputusan (null untuk event deteksi oleh scan). |
| [alert](alert.md) | - | ForeignKey (`CASCADE`) ke `Alert` yang riwayat statusnya dicatat oleh event ini. |
| [created_at](created_at.md) | - | DateTimeField (`auto_now_add=True`) waktu pencatatan event atau keputusan peninjau. |
| [note](note.md) | - | TextField opsional alasan keputusan (wajib terisi untuk setiap keputusan manusia). |
| [status](status.md) | - | CharField pilihan `Status` yang ditetapkan oleh event ini. |

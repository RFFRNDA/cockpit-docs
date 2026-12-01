# Attributes (ReviewParticipant)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approves_too](approves_too.md) | - | Penanda boolean apakah peserta review memegang hak `FINALIZE` saat pengajuan sehingga sel matriksnya merupakan sel tahap approval. |
| [batch](batch.md) | - | Relasi foreign key ke `PaymentBatch` tempat pengguna berpartisipasi pada review Treasury. |
| [user](user.md) | - | Relasi foreign key ke pengguna yang memiliki kolom pada tahap review saat proposal diajukan. |

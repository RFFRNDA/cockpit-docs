# Attributes (InvestorResponse)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [question](question.md) | - | Relasi ForeignKey ke InvestorQuestion yang dijawab. |
| [replied_at](replied_at.md) | - | Waktu pengiriman balasan yang dicatat otomatis. |
| [responder](responder.md) | - | Relasi ForeignKey opsional ke akun pengguna yang memberikan balasan. |
| [responder_name](responder_name.md) | - | The responder's full name, else username; None without a responder. |
| [response_text](response_text.md) | - | Isi teks jawaban terhadap pertanyaan investor. |

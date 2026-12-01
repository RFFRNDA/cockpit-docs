# InvestorResponse

Model balasan atas suatu InvestorQuestion dari akun penanggap.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.Model`

```python
class InvestorResponse
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [question](attributes/question.md) | Relasi ForeignKey ke InvestorQuestion yang dijawab. |
| [replied_at](attributes/replied_at.md) | Waktu pengiriman balasan yang dicatat otomatis. |
| [responder](attributes/responder.md) | Relasi ForeignKey opsional ke akun pengguna yang memberikan balasan. |
| [responder_name](attributes/responder_name.md) | The responder's full name, else username; None without a responder. |
| [response_text](attributes/response_text.md) | Isi teks jawaban terhadap pertanyaan investor. |

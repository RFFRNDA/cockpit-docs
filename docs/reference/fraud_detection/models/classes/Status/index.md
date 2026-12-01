# Status

The case states of the architecture doc §7.1, in the order a case moves.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.TextChoices`

```python
class Status
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ACTION_PENDING](attributes/ACTION_PENDING.md) | Pilihan status `'action_pending'` saat kasus menunggu tindakan lanjutan. |
| [CONFIRMED_CONTROL_BREACH](attributes/CONFIRMED_CONTROL_BREACH.md) | Pilihan status `'confirmed_control_breach'` untuk temuan yang dikonfirmasi sebagai pelanggaran kontrol. |
| [ESCALATED](attributes/ESCALATED.md) | Pilihan status `'escalated'` saat kasus diteruskan ke Internal Audit. |
| [INVESTIGATING](attributes/INVESTIGATING.md) | Pilihan status `'investigating'` saat temuan sedang diperiksa oleh peninjau. |
| [NEW](attributes/NEW.md) | Pilihan status `'new'` untuk alert baru sebelum ada keputusan peninjau. |
| [REFERRED](attributes/REFERRED.md) | Pilihan status `'referred_for_fraud_investigation'` saat kasus diteruskan untuk investigasi dugaan fraud. |
| [RESOLVED_LEGITIMATE](attributes/RESOLVED_LEGITIMATE.md) | Pilihan status `'resolved_legitimate'` untuk temuan yang ditutup sebagai transaksi wajar. |
| [TRIAGE](attributes/TRIAGE.md) | Pilihan status `'triage'` untuk tahap pemilahan awal alert. |
| [WAITING_INFORMATION](attributes/WAITING_INFORMATION.md) | Pilihan status `'waiting_information'` saat kasus menunggu data atau penjelasan tambahan. |

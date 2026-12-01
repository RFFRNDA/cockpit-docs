# Alert

One match of one rule version, identified by what it matched (`fingerprint`).

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class Alert
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [currency](attributes/currency.md) | CharField opsional kode mata uang untuk nilai `exposure`. |
| [detected_at](attributes/detected_at.md) | DateTimeField (`auto_now_add=True`) waktu pertama kali alert dideteksi. |
| [exposure](attributes/exposure.md) | DecimalField opsional nilai transaksi yang berpotensi terdampak pada temuan aturan. |
| [fingerprint](attributes/fingerprint.md) | CharField hash kunci alami objek temuan agar pemindaian ulang mengenali alert yang sama. |
| [last_seen_at](attributes/last_seen_at.md) | DateTimeField waktu pemindaian terakhir yang masih mencocokkan alert ini. |
| [objects](attributes/objects.md) | Manager default `Alert` berbasis `AlertQuerySet`. |
| [risk_score](attributes/risk_score.md) | PositiveSmallIntegerField opsional skor prioritas antrean 0 sampai 100 yang diperbarui saat pemindaian dan keputusan. |
| [rule](attributes/rule.md) | The catalog entry this alert was raised by; None for a rule since removed. |
| [rule_key](attributes/rule_key.md) | CharField kunci aturan deteksi yang membangkitkan alert ini. |
| [rule_version](attributes/rule_version.md) | CharField versi aturan deteksi saat alert ini dibuat. |
| [severity](attributes/severity.md) | CharField pilihan `Severity` yang menyatakan tingkat keparahan risiko alert. |
| [status_label](attributes/status_label.md) | Label of `status`, which only `with_status()` annotates. |
| [summary](attributes/summary.md) | TextField ringkasan kalimat temuan yang ditampilkan kepada peninjau. |

## Methods

| Method | Description |
| :--- | :--- |
| [decide](methods/decide.md) | Record a reviewer's decision. The note is the reason, and it is required. |
| [evidence_version](methods/evidence_version.md) | A hash of what the alert says and every row behind it, so an agent's reading of it can be dated. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint per kombinasi `rule_key`, `rule_version`, dan `fingerprint` serta index pada `-detected_at`. |

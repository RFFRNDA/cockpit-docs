# Attributes (Alert)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [currency](currency.md) | - | CharField opsional kode mata uang untuk nilai `exposure`. |
| [detected_at](detected_at.md) | - | DateTimeField (`auto_now_add=True`) waktu pertama kali alert dideteksi. |
| [exposure](exposure.md) | - | DecimalField opsional nilai transaksi yang berpotensi terdampak pada temuan aturan. |
| [fingerprint](fingerprint.md) | - | CharField hash kunci alami objek temuan agar pemindaian ulang mengenali alert yang sama. |
| [last_seen_at](last_seen_at.md) | - | DateTimeField waktu pemindaian terakhir yang masih mencocokkan alert ini. |
| [objects](objects.md) | - | Manager default `Alert` berbasis `AlertQuerySet`. |
| [risk_score](risk_score.md) | - | PositiveSmallIntegerField opsional skor prioritas antrean 0 sampai 100 yang diperbarui saat pemindaian dan keputusan. |
| [rule](rule.md) | - | The catalog entry this alert was raised by; None for a rule since removed. |
| [rule_key](rule_key.md) | - | CharField kunci aturan deteksi yang membangkitkan alert ini. |
| [rule_version](rule_version.md) | - | CharField versi aturan deteksi saat alert ini dibuat. |
| [severity](severity.md) | - | CharField pilihan `Severity` yang menyatakan tingkat keparahan risiko alert. |
| [status_label](status_label.md) | - | Label of `status`, which only `with_status()` annotates. |
| [summary](summary.md) | - | TextField ringkasan kalimat temuan yang ditampilkan kepada peninjau. |

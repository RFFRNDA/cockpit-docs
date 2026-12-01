# Functions (fraud_detection.models)

| Function | Description |
| :--- | :--- |
| [latest_scan](latest_scan.md) | Mengembalikan objek `ScanRun` terbaru yang telah memiliki waktu selesai (`finished_at__isnull=False`), atau `None`. |
| [record](record.md) | Upsert one rule finding; returns True when it raised a new alert. |
| [subject](subject.md) | Who a finding is about, from its first evidence row: the vendor, else the account, else the document. |

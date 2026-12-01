# Methods (ReportCreateView)

| Method | Description |
| :--- | :--- |
| [form_valid](form_valid.md) | Menghitung progres baru elemen dalam rentang 0-100, menyimpan ke `ShipElement.progress`, dan mencatat `current_progress` pada laporan. |
| [get_context_data](get_context_data.md) | Menyertakan objek `ShipElement` target sebagai 'element' ke dalam konteks template. |
| [get_success_url](get_success_url.md) | Mengarahkan kembali ke halaman detail elemen terkait (`monitoring:element_detail`). |

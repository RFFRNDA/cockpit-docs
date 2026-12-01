# Attributes (AnswerPlan)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [changed](changed.md) | `int` | Jumlah baris dalam cakupan yang sebelumnya memegang jawaban berlawanan dan akan diubah ke jawaban baru. |
| [covered](covered.md) | - | The lines that hold this answer when it is done: all but the ones skipped. |
| [fresh](fresh.md) | `int` | Jumlah baris dalam cakupan yang belum memiliki jawaban sama sekali. |
| [reworded](reworded.md) | `int` | Jumlah baris dengan jawaban sama yang catatan (`remark`) miliknya berubah karena catatan baru diberikan. |
| [same](same.md) | `int` | Jumlah baris yang sudah memegang jawaban serta catatan yang sama dan dibiarkan tidak berubah. |
| [skipped](skipped.md) | `int` | Jumlah baris yang dilewati karena pembayarannya sudah dibayar atau dibatalkan di ERP. |
| [token](token.md) | `str` | Digest SHA-256 atas daftar baris, statusnya, dan jawaban saat ini untuk memvalidasi konsistensi sebelum penulisan massal. |
| [total](total.md) | `int` | Jumlah seluruh baris proposal yang tercakup dalam rencana jawaban massal. |
| [write](write.md) | `tuple` | Tuple berisi ID baris yang akan ditulis atau diperbarui keputusannya. |
| [writes](writes.md) | - | Properti yang mengembalikan jumlah baris yang mengalami perubahan keputusan atau catatan (`fresh + changed + reworded`). |

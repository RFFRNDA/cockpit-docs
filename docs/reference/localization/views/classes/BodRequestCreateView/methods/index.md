# Methods (BodRequestCreateView)

| Method | Description |
| :--- | :--- |
| [form_valid](form_valid.md) | Mengisi `status` permintaan baru dengan `BodRequest.STARTING_STATUS` sebelum menyimpan form. |
| [get_context_data](get_context_data.md) | Menambahkan judul halaman 'Tambah BoD Request' ke konteks template. |
| [get_form](get_form.md) | Menyembunyikan input field `project` dengan `HiddenInput` apabila parameter `?project_id=` tersedia. |
| [get_initial](get_initial.md) | Mengisi nilai awal field `project` dari query parameter `?project_id=` bila dikirim. |

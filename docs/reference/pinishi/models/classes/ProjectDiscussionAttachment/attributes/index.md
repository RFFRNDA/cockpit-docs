# Attributes (ProjectDiscussionAttachment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [DOCUMENT](DOCUMENT.md) | - | Label bawaan 'Dokumen' untuk jenis lampiran selain gambar, video, dan audio. |
| [file](file.md) | - | Berkas lampiran pesan diskusi yang disimpan di `pinishi_discussion/` dengan validasi lampiran diskusi. |
| [kind_label](kind_label.md) | - | Properti yang mengembalikan label jenis lampiran (`Voice Note`, `Gambar`, `Video`, `Audio`, atau `Dokumen`). |
| [KIND_LABELS](KIND_LABELS.md) | - | Pemetaan tipe dokumen (`picture`, `video`, `audio`) ke label bahasa Indonesia untuk kutipan pesan. |
| [message](message.md) | - | FK ke `ProjectDiscussionMessage` induk yang memuat lampiran ini. |
| [VOICE_NOTE](VOICE_NOTE.md) | - | Label 'Voice Note' untuk lampiran audio dengan ekstensi voice note. |

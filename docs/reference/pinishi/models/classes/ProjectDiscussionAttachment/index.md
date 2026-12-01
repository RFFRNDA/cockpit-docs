# ProjectDiscussionAttachment

A file in a discussion message: a picture, document, video or voice note.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `FileNamesMixin`, `models.Model`

```python
class ProjectDiscussionAttachment
```

## Remarks

Rows of their own, like `ObstacleDocument`: WhatsApp sends one file per message, but nothing about a
message limits it to one.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DOCUMENT](attributes/DOCUMENT.md) | Label bawaan 'Dokumen' untuk jenis lampiran selain gambar, video, dan audio. |
| [file](attributes/file.md) | Berkas lampiran pesan diskusi yang disimpan di `pinishi_discussion/` dengan validasi lampiran diskusi. |
| [kind_label](attributes/kind_label.md) | Properti yang mengembalikan label jenis lampiran (`Voice Note`, `Gambar`, `Video`, `Audio`, atau `Dokumen`). |
| [KIND_LABELS](attributes/KIND_LABELS.md) | Pemetaan tipe dokumen (`picture`, `video`, `audio`) ke label bahasa Indonesia untuk kutipan pesan. |
| [message](attributes/message.md) | FK ke `ProjectDiscussionMessage` induk yang memuat lampiran ini. |
| [VOICE_NOTE](attributes/VOICE_NOTE.md) | Label 'Voice Note' untuk lampiran audio dengan ekstensi voice note. |

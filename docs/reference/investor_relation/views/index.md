# investor_relation.views

View Django untuk dashboard Investor Relation, pengiriman pertanyaan investor, pemungutan suara proposal, dan unggah dokumen.

## Definition

- **Type:** Module
- **Module:** Investor Relation
- **Namespace:** `investor_relation.views`

## Classes

| Class | Description |
| :--- | :--- |
| [CastVoteView](classes/CastVoteView/index.md) | Record the signed-in user's vote; the unique constraint on Vote refuses a second one. |
| [RelationsDashboardView](classes/RelationsDashboardView/index.md) | TemplateView untuk menampilkan dashboard Investor Relation beserta pengumuman, rapat, proposal voting, tanya-jawab, dan Digital Data Room. |
| [SubmitQuestionView](classes/SubmitQuestionView/index.md) | View untuk memproses pengiriman pertanyaan baru dari investor. |
| [UploadDocumentView](classes/UploadDocumentView/index.md) | View untuk memproses pengunggahan dokumen investasi ke Digital Data Room beserta ringkasan AI simulasi dan jejak audit. |

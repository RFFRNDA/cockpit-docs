# investor_relation.models

Model basis data untuk pengumuman, rapat, voting proposal, FAQ, tanya-jawab investor, serta manajemen dokumen dan jejak auditnya.

## Definition

- **Type:** Module
- **Module:** Investor Relation
- **Namespace:** `investor_relation.models`

## Classes

| Class | Description |
| :--- | :--- |
| [Announcement](classes/Announcement/index.md) | Model pengumuman resmi untuk Investor mencakup pembaruan proyek, laporan keuangan, RUPS (AGM), dan kepatuhan regulasi. |
| [DocumentApproval](classes/DocumentApproval/index.md) | Model catatan persetujuan atau penolakan terhadap sebuah InvestmentDocument. |
| [DocumentAuditTrail](classes/DocumentAuditTrail/index.md) | Model log jejak audit aktivitas pengguna terhadap InvestmentDocument di Digital Data Room. |
| [DocumentVersion](classes/DocumentVersion/index.md) | Model versi berkas untuk InvestmentDocument dengan nomor versi unik per dokumen. |
| [FAQ](classes/FAQ/index.md) | Model pasangan pertanyaan yang sering diajukan (FAQ) dan jawabannya bagi investor. |
| [InvestmentDocument](classes/InvestmentDocument/index.md) | Model dokumen investasi pada Digital Data Room yang terikat ke suatu Project dan dikelompokkan berdasarkan kategori. |
| [InvestorQuestion](classes/InvestorQuestion/index.md) | Model pertanyaan yang dikirimkan oleh investor ke meja hubungan investor. |
| [InvestorResponse](classes/InvestorResponse/index.md) | Model balasan atas suatu InvestorQuestion dari akun penanggap. |
| [Meeting](classes/Meeting/index.md) | Model jadwal pertemuan atau rapat dengan investor beserta tautan dan agendanya. |
| [Vote](classes/Vote/index.md) | One account's vote on one proposal. |
| [VotingProposal](classes/VotingProposal/index.md) | Model proposal pemungutan suara investor dengan rentang tanggal pelaksanaan dan manajer VotingProposalQuerySet. |
| [VotingProposalQuerySet](classes/VotingProposalQuerySet/index.md) | QuerySet kustom untuk VotingProposal yang menyediakan anotasi rekapitulasi jumlah suara. |

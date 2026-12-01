# Classes (investor_relation.models)

| Class | Description |
| :--- | :--- |
| [Announcement](Announcement/index.md) | Model pengumuman resmi untuk Investor mencakup pembaruan proyek, laporan keuangan, RUPS (AGM), dan kepatuhan regulasi. |
| [DocumentApproval](DocumentApproval/index.md) | Model catatan persetujuan atau penolakan terhadap sebuah InvestmentDocument. |
| [DocumentAuditTrail](DocumentAuditTrail/index.md) | Model log jejak audit aktivitas pengguna terhadap InvestmentDocument di Digital Data Room. |
| [DocumentVersion](DocumentVersion/index.md) | Model versi berkas untuk InvestmentDocument dengan nomor versi unik per dokumen. |
| [FAQ](FAQ/index.md) | Model pasangan pertanyaan yang sering diajukan (FAQ) dan jawabannya bagi investor. |
| [InvestmentDocument](InvestmentDocument/index.md) | Model dokumen investasi pada Digital Data Room yang terikat ke suatu Project dan dikelompokkan berdasarkan kategori. |
| [InvestorQuestion](InvestorQuestion/index.md) | Model pertanyaan yang dikirimkan oleh investor ke meja hubungan investor. |
| [InvestorResponse](InvestorResponse/index.md) | Model balasan atas suatu InvestorQuestion dari akun penanggap. |
| [Meeting](Meeting/index.md) | Model jadwal pertemuan atau rapat dengan investor beserta tautan dan agendanya. |
| [Vote](Vote/index.md) | One account's vote on one proposal. |
| [VotingProposal](VotingProposal/index.md) | Model proposal pemungutan suara investor dengan rentang tanggal pelaksanaan dan manajer VotingProposalQuerySet. |
| [VotingProposalQuerySet](VotingProposalQuerySet/index.md) | QuerySet kustom untuk VotingProposal yang menyediakan anotasi rekapitulasi jumlah suara. |

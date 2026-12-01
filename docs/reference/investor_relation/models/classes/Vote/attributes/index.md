# Attributes (Vote)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [cast_at](cast_at.md) | - | Waktu pemberian suara yang dicatat otomatis. |
| [choice](choice.md) | - | Pilihan suara yang diberikan sesuai daftar pada CHOICES. |
| [CHOICES](CHOICES.md) | - | Daftar pilihan suara voting yaitu 'yes', 'no', dan 'abstain'. |
| [proposal](proposal.md) | - | Relasi ForeignKey ke VotingProposal yang diberi suara. |
| [voter](voter.md) | - | Relasi ForeignKey opsional ke akun pemilih dengan batasan unik satu suara per proposal bila voter terisi. |

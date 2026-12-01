# RiskAssessment

One run of the risk engine. A project's risk history is its assessments by date.

## Definition

- **Type:** Class
- **Namespace:** `risk_engine.models`
- **Bases:** `models.Model`

```python
class RiskAssessment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [assessment_date](attributes/assessment_date.md) | Waktu eksekusi penilaian risiko yang dicatat otomatis saat objek dibuat. |
| [cash_flow_risk](attributes/cash_flow_risk.md) | Nilai risiko likuiditas dan arus kas proyek dalam rentang 0 hingga 100. |
| [cost_risk](attributes/cost_risk.md) | Nilai probabilitas pembengkakan biaya proyek dalam rentang 0 hingga 100. |
| [delay_risk](attributes/delay_risk.md) | Nilai probabilitas keterlambatan jadwal proyek dalam rentang 0 hingga 100. |
| [engineering_risk](attributes/engineering_risk.md) | Nilai risiko teknis dan desain rekayasa proyek dalam rentang 0 hingga 100. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke InvestmentProject yang dinilai risikonya. |
| [investment_score](attributes/investment_score.md) | Letter rating of `overall_score`. |
| [overall_score](attributes/overall_score.md) | Skor Risk keseluruhan proyek pada skala hingga 100 dengan nilai lebih tinggi menandakan risiko lebih tinggi. |
| [quality_risk](attributes/quality_risk.md) | Nilai risiko cacat mutu atau pengerjaan ulang dalam rentang 0 hingga 100. |
| [vendor_risk](attributes/vendor_risk.md) | Nilai risiko rantai pasok atau kegagalan pemasok dalam rentang 0 hingga 100. |

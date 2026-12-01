# IppWbsLine

Dataclass satu baris IPP pada tab WBS beserta anggaran saat ini dan daftar kesenjangan data WBS-nya.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class IppWbsLine(account: ControlAccount, cb: Decimal, gaps: list[str])
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [account](attributes/account.md) | Instance `ControlAccount` baris IPP pada tab WBS. |
| [cb](attributes/cb.md) | Nilai current budget baris IPP ini dalam IDR. |
| [gaps](attributes/gaps.md) | Daftar label kesenjangan data WBS (`wbs_gaps`) yang menghalangi evaluasi baris ini. |
| [node](attributes/node.md) | Property yang mengambil objek `WBSNode` terkait melalui `account.wbs_node`. |
| [used_pct](attributes/used_pct.md) | The ERP's used amount over this line's budget: the percentage the ERP's WBS screen shows beside a node, which reads as work done unless progress stands next to it. |

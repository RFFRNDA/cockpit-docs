# Attributes (IppWbsLine)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [account](account.md) | `ControlAccount` | Instance `ControlAccount` baris IPP pada tab WBS. |
| [cb](cb.md) | `Decimal` | Nilai current budget baris IPP ini dalam IDR. |
| [gaps](gaps.md) | `list[str]` | Daftar label kesenjangan data WBS (`wbs_gaps`) yang menghalangi evaluasi baris ini. |
| [node](node.md) | - | Property yang mengambil objek `WBSNode` terkait melalui `account.wbs_node`. |
| [used_pct](used_pct.md) | `Decimal \| None` | The ERP's used amount over this line's budget: the percentage the ERP's WBS screen shows beside a node, which reads as work done unless progress stands next to it. |

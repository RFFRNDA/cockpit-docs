# national_consolidator.models

Model konsolidasi proyek nasional per wilayah beserta proxy model TaskRegister.

## Definition

- **Type:** Module
- **Module:** National Consolidator
- **Namespace:** `national_consolidator.models`

## Classes

| Class | Description |
| :--- | :--- |
| [ConsolidatedTask](classes/ConsolidatedTask/index.md) | Proxy model to expose TaskRegister in the national_consolidator app. Allows us to create ModelForm and use in function‑based view without altering the original Pinishi model. |
| [NationalConsolidatedProject](classes/NationalConsolidatedProject/index.md) | Model pemetaan one-to-one antara Project Pinishi dengan wilayah, tingkat prioritas, dan catatan konsolidasi. |
| [RegionChoices](classes/RegionChoices/index.md) | Pilihan wilayah konsolidasi nasional yaitu Wilayah Barat, Wilayah Tengah, dan Wilayah Timur. |

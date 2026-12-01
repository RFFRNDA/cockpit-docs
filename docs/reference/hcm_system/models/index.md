# hcm_system.models

Mendefinisikan model data sistem HCM yang meliputi Dimension, Criterion, Staff, Assessment, dan AssessmentValue.

## Definition

- **Type:** Module
- **Module:** HCM System
- **Namespace:** `hcm_system.models`

## Classes

| Class | Description |
| :--- | :--- |
| [Assessment](classes/Assessment/index.md) | Model penilaian kinerja seorang Staff oleh atasannya beserta nilai akhir (final_grade) dan waktu pencatatan. |
| [AssessmentValue](classes/AssessmentValue/index.md) | Model skor penilaian per Criterion di dalam satu Assessment. |
| [Criterion](classes/Criterion/index.md) | Model kriteria penilaian kinerja yang berada di bawah satu Dimension. |
| [Dimension](classes/Dimension/index.md) | Model dimensi kompetensi atau aspek penilaian kinerja dengan nama unik. |
| [Staff](classes/Staff/index.md) | Model profil karyawan HCM beserta nomor induk, divisi, departemen, akun pengguna, dan relasi ke atasan. |

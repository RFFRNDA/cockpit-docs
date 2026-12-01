# agent_insight.models

Insight yang sudah jadi, ditarik dari Agent Monitoring.

## Definition

- **Type:** Module
- **Module:** Agent Insight
- **Namespace:** `agent_insight.models`

## Remarks

Cockpit tidak menghitung apa pun di sini. Agent Monitoring yang menjalankan
agent-nya ke LLM on-premise, menyimpan hasilnya, dan menyediakan feed; app ini
menyalin feed itu ke database Cockpit sendiri supaya layar di sini tidak
bergantung pada layanan seberang saat dibuka.

Arahnya tarik, bukan dorong. Yang punya database yang punya migrasinya, jadi
tidak ada layanan lain yang menulis ke tabel ini -- yang ada cuma command di
repo ini yang membacanya lewat HTTP.

**Riwayat itu tabelnya sendiri.** Satu run agent menulis satu baris insight baru
per proyek, tidak pernah menimpa yang kemarin. Jadi "insight kemarin begini,
hari ini begini" cukup dijawab dengan dua baris, dan yang terbaru per
(app_label, target) adalah keadaan sekarang. Aturan itu datang dari feed-nya
sendiri (`meta.aturan`), bukan tafsiran sini.

## Classes

| Class | Description |
| :--- | :--- |
| [AgentInsight](classes/AgentInsight/index.md) | Satu insight tentang satu target, pada satu waktu. |
| [InsightPull](classes/InsightPull/index.md) | Satu kali penarikan, berhasil maupun gagal. |

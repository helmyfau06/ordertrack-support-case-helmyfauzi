# Escalation Report Index — OrderTrack v2.4

## 1. Purpose
Folder ini berisi laporan eskalasi individual untuk tiket yang memerlukan tindak lanjut teknis atau koordinasi lintas fungsi. Setiap laporan dapat dibaca secara mandiri oleh resolver group.

Dokumen ini merupakan **initial escalation package berdasarkan skenario technical test**, bukan bukti bahwa pemeriksaan production telah dilakukan.

## 2. Ticket Register

| Ticket | Issue | Lokasi | Fokus tindak lanjut | Report |
|---|---|---|---|---|
| #102 | Order Submission Error (ERR_504) | Bandung | Status transaksi dan risiko duplicate/partial processing | [ER-102](ER-102-order-submission.md) |
| #103 | Delivery Confirmation Error (HTTP 504) | Surabaya | Alur Confirm Delivery dan antrean kendaraan | [ER-103](ER-103-delivery-confirmation.md) |
| #104 | Password Reset Email Not Received | Semarang | Email delivery dan perubahan sender | [ER-104](ER-104-password-reset.md) |
| #105 | SKU Price Discrepancy | Bekasi | Sumber harga, effective period, dampak transaksi | [ER-105](ER-105-sku-price-discrepancy.md) |
| #106 | Invalid Session / Token Expired | Medan | Perilaku session/authentication | [ER-106](ER-106-invalid-session.md) |

Ticket #101 tidak dibuatkan technical incident escalation report karena merupakan privileged access request yang harus ditahan sampai official ticket dan written approval dari System Owner tersedia. Keputusan ini dicatat pada `01-prioritization-compliance.md`.

## 3. Cross-Ticket Correlation
- #102 dan #103 sama-sama melaporkan HTTP 504-family errors, tetapi proses bisnisnya berbeda.
- #106 melaporkan Invalid Session / Token Expired; rekan kerja di lokasi yang sama dilaporkan mengalami HTTP 504 saat Order Submission.
- Gejala #102, #103, dan laporan tambahan pada #106 dapat dibandingkan berdasarkan waktu, komponen, dan dependency, tetapi **belum terbukti memiliki root cause yang sama**.
- Perubahan session mechanism pada deployment v2.4 merupakan investigation lead untuk #106; perubahan sender Reset Password merupakan investigation lead untuk #104.
- Tidak ada confirmed root cause dalam skenario yang diberikan.

## 4. Standard Report Structure
Setiap laporan menggunakan struktur konsisten: (1) Ticket Information, (2) Incident Summary, (3) Business Impact, (4) Facts & Observations, (5) Initial L1 Assessment, (6) Evidence & Findings, (7) Data Integrity & Safety Considerations, (8) Suspected Cause / Investigation Leads, (9) L2 / Resolver Group Investigation Request, dan (10) Required Information & Handover.

## 5. Reporting Rules & Limitations
- **Fact** adalah informasi eksplisit dari skenario.
- **Observation** hanya berisi hasil pemeriksaan yang benar-benar tersedia. Jika tidak ada, nyatakan belum tersedia.
- **Hypothesis / Investigation Lead** adalah kemungkinan yang perlu diuji, bukan kesimpulan.
- **Confirmed Root Cause** hanya boleh dinyatakan setelah didukung bukti dan dikonfirmasi pihak berwenang.
- Exact timestamp, reference ID, screenshot, log, dan hasil pemeriksaan aktual belum disediakan kecuali disebutkan eksplisit.
- Jangan menyatakan L1 telah memeriksa production database, server, infrastructure, configuration, atau source code.
- Jangan meminta atau menyertakan password, OTP, session token, reset link, cookie, atau authentication credentials.
- Untuk #102, jangan meminta user melakukan retry sebelum status transaksi sebelumnya diverifikasi melalui mekanisme resmi.

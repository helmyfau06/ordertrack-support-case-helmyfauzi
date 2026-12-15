# Escalation Report — ER-106: Invalid Session / Token Expired

## 1. Ticket Information

| Attribute | Detail |
|---|---|
| Ticket ID | #106 |
| Received Time | Monday, 08:28 |
| Channel | Support Portal |
| Reporter | Medan Distributor Admin |
| Affected Process | Login |
| Reported Error | Invalid Session / Token Expired |
| Application | OrderTrack v2.4 |
| Initial Classification | Incident |
| Provisional Impact | Medium sementara; cakupan belum diketahui |
| Provisional Urgency | High sementara karena closing day |

*Impact dan urgency bersifat provisional, mengacu pada [01-prioritization-compliance.md](../01-prioritization-compliance.md). Bukan priority code atau SLA resmi.*

## 2. Incident Summary

Admin distributor Medan melaporkan tidak dapat login dan menerima Invalid Session / Token Expired meskipun menggunakan password yang benar. Sebagai informasi tambahan, rekan kerja di lokasi yang sama dilaporkan mengalami HTTP 504 saat Order Submission. Kedua gejala harus dicatat dan dianalisis terpisah; keterkaitannya belum terbukti.

## 3. Business Impact

- User yang melapor tidak dapat mengakses OrderTrack melalui login.
- Aktivitas operasional yang memerlukan akses aplikasi berpotensi terhambat.
- Terdapat laporan tambahan HTTP 504 pada Order Submission dari rekan kerja di lokasi yang sama.
- Jumlah user yang mengalami Invalid Session dan cakupan lokasi lain belum diketahui.

## 4. Facts & Observations

### Facts dari skenario
- Laporan diterima pukul 08:28 melalui Support Portal.
- User melaporkan Invalid Session / Token Expired.
- User menyatakan menggunakan password yang benar.
- Rekan kerja di lokasi yang sama dilaporkan mengalami HTTP 504 saat Order Submission.
- Deployment v2.4 mencakup perubahan Login Session Mechanism.

### Observations
Belum tersedia hasil reproduksi, session/authentication logs, browser/device diagnostics, atau konfirmasi user lain. Pernyataan password benar adalah informasi dari user dan tidak membuktikan penyebab session error.

## 5. Initial L1 Assessment

- Konfirmasi exact timestamp dan timezone login gagal.
- Pastikan apakah masalah terjadi pada satu user atau beberapa user.
- Catat browser, perangkat, dan langkah sebelum error secara aman.
- Minta screenshot tersanitasi tanpa token atau informasi autentikasi.
- Konfirmasi tahap login ketika pesan muncul.
- Catat HTTP 504 rekan kerja sebagai gejala tambahan terpisah, termasuk waktu dan proses.
- Ikuti prosedur troubleshooting user-facing yang disetujui.
- Jangan meminta password, OTP, session token, cookie, reset link, atau authentication credential.

## 6. Evidence & Findings

| Evidence | Status |
|---|---|
| User report: Invalid Session / Token Expired | Tersedia dalam skenario |
| User states password is correct | Dilaporkan user |
| Rekan kerja mengalami HTTP 504 pada Order Submission | Dilaporkan sebagai informasi tambahan |
| Exact timestamp login failure | Belum tersedia |
| Browser/device details | Belum tersedia |
| Screenshot tersanitasi | Belum tersedia |
| Session/authentication logs | Belum tersedia untuk L1 |
| Scope pengguna terdampak | Belum diketahui |

## 7. Data Integrity & Safety Considerations

Penanganan harus menjaga kerahasiaan autentikasi. Jangan meminta password, OTP, session token, cookie, atau reset link; jangan meminta user menyalin token dari browser/developer tools. Gejala HTTP 504 dicatat terpisah dan tidak digabung sebagai satu incident tanpa bukti.

## 8. Suspected Cause / Investigation Leads

- Perubahan Login Session Mechanism pada deployment v2.4 mungkin relevan.
- Perlu diperiksa pola berdasarkan waktu, browser, perangkat, atau cakupan user.
- HTTP 504 pada Order Submission mungkin berkaitan dengan gangguan lain atau merupakan masalah terpisah.
- Korelasi waktu/lokasi saja tidak cukup untuk menyimpulkan root cause sama.

Belum ada confirmed root cause berdasarkan informasi skenario.

## 9. L2 / Resolver Group Investigation Request

- Periksa session/authentication behavior berdasarkan timestamp dan identifier yang aman.
- Evaluasi perubahan Login Session Mechanism pada deployment v2.4.
- Periksa pola browser, perangkat, user scope, atau kondisi session.
- Nilai HTTP 504 pada Order Submission sebagai gejala terpisah dan bandingkan waktu/komponen dengan #102 dan #103.
- Tentukan apakah terdapat shared dependency atau pola gangguan sama.
- Berikan troubleshooting/workaround yang aman untuk L1 dan user.

## 10. Required Information & Handover

- Exact timestamp dan timezone login failure.
- User/site scope sesuai prosedur identifikasi.
- Browser dan perangkat.
- Tahap kejadian dan langkah reproduksi.
- Screenshot tersanitasi.
- Timestamp dan detail non-sensitive HTTP 504 pada rekan kerja.
- Hasil troubleshooting L1 melalui prosedur resmi.

**Handover:** Fokus awal adalah investigasi perilaku session/authentication dan pemetaan cakupan pengguna. HTTP 504 dicatat sebagai indikasi tambahan untuk analisis korelasi, bukan bukti root cause bersama.

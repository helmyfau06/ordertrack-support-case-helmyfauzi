# Escalation Report — ER-104: Password Reset Email Not Received

## 1. Ticket Information

| Attribute | Detail |
|---|---|
| Ticket ID | #104 |
| Received Time | Monday, 08:24 |
| Channel | Support Portal |
| Reporter | Semarang Distributor Admin |
| Affected Process | Password Reset |
| Reported Issue | Reset Password email not received |
| Reported Duration | Since the previous day |
| Application | OrderTrack v2.4 |
| Initial Classification | Incident |
| Provisional Impact | Medium |
| Provisional Urgency | Medium |

*Impact dan urgency bersifat provisional, mengacu pada [01-prioritization-compliance.md](../01-prioritization-compliance.md). Bukan priority code atau SLA resmi.*

## 2. Incident Summary

Admin distributor Semarang melaporkan email Reset Password tidak diterima sejak hari sebelumnya. User telah mencoba fitur Reset Password, tetapi email tidak masuk. Deployment v2.4 mengubah sender menjadi `noreply@ordertrack-sys.id`. Perubahan ini merupakan investigation lead, bukan penyebab terkonfirmasi.

## 3. Business Impact

- User belum dapat menyelesaikan pemulihan password melalui email.
- Akses user ke OrderTrack dapat terhambat apabila tidak dapat login.
- Cakupan user/distributor lain belum diketahui.
- Durasi sejak hari sebelumnya perlu diperjelas dengan timestamp.

## 4. Facts & Observations

### Facts dari skenario
- Laporan diterima pukul 08:24 melalui Support Portal.
- User melaporkan email Reset Password tidak diterima sejak hari sebelumnya.
- User telah mencoba fitur Reset Password.
- Deployment v2.4 mengubah sender menjadi `noreply@ordertrack-sys.id`.

### Observations
Belum tersedia hasil pemeriksaan email delivery, mail server logs, spam filtering, sender configuration, atau konfirmasi mail administrator. Belum diketahui apakah email tidak terkirim, tertunda, ditolak, atau masuk folder lain.

## 5. Initial L1 Assessment

- Konfirmasi waktu permintaan reset dan apakah user menerima pesan konfirmasi aplikasi.
- Minta user memeriksa Spam/Junk dan folder lain sesuai kebijakan email organisasi.
- Pastikan alamat email akun melalui prosedur verifikasi identitas resmi.
- Tanyakan apakah user lain mengalami masalah serupa.
- Catat sender/domain dari sumber resmi jika terlihat.
- Kumpulkan screenshot tersanitasi tanpa reset link atau informasi sensitif.
- Jangan meminta password, OTP, reset link, atau authentication credential.

## 6. Evidence & Findings

| Evidence | Status |
|---|---|
| User report: reset email tidak diterima | Tersedia dalam skenario |
| User telah mencoba Reset Password | Dilaporkan user |
| Exact timestamp permintaan reset | Belum tersedia |
| Folder Spam/Junk diperiksa | Belum dikonfirmasi |
| Screenshot tersanitasi | Belum tersedia |
| Email delivery/mail server logs | Belum tersedia untuk L1 |
| Konfirmasi mail administrator | Belum tersedia |

## 7. Data Integrity & Safety Considerations

Penanganan harus menjaga keamanan akun. Jangan meminta password, OTP, reset link, atau token; jangan meminta user meneruskan email reset yang berisi tautan sensitif. Verifikasi identitas dan alamat email hanya melalui prosedur resmi. L1 tidak mengubah sender configuration atau mail settings.

## 8. Suspected Cause / Investigation Leads

- Perubahan sender pada deployment v2.4 mungkin relevan.
- Email dapat tertunda, ditolak, ter-filter, atau mengalami kendala delivery lain.
- Perlu dipastikan apakah dampak hanya pada satu user atau lebih luas.
- Perubahan sender belum dapat dinyatakan sebagai penyebab tanpa delivery evidence.

Belum ada confirmed root cause berdasarkan informasi skenario.

## 9. L2 / Resolver Group Investigation Request

- Periksa status email delivery berdasarkan timestamp dan recipient yang diverifikasi melalui kanal aman.
- Periksa mail server logs dan delivery/bounce status.
- Validasi sender configuration terkait `noreply@ordertrack-sys.id`.
- Periksa spam filtering, domain policy, atau allowlisting bersama mail/infrastructure administrator.
- Tentukan cakupan user terdampak.
- Berikan arahan pemulihan yang aman kepada L1.

## 10. Required Information & Handover

- Exact timestamp permintaan reset dan timezone.
- User/account identifier sesuai prosedur aman (bukan password/token).
- Konfirmasi pemeriksaan Spam/Junk.
- Pesan/status aplikasi setelah permintaan reset.
- Apakah user lain terdampak.
- Screenshot tersanitasi tanpa reset link atau informasi autentikasi.

**Handover:** Fokus eskalasi adalah memastikan status delivery dan memvalidasi sender/email handling. Root cause belum dapat ditetapkan dari informasi skenario.

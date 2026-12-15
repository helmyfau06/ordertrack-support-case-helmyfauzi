# Ticket Prioritization, Reasoning & Compliance

## 1. Tujuan
Dokumen ini menjelaskan initial classification, provisional prioritization, business impact, keputusan penanganan L1, dan penilaian Digital Compliance untuk Ticket #101–#106.

## 2. Dasar Penilaian
Prioritas incident dinilai menggunakan dua dimensi:

- **Impact:** besarnya dampak terhadap pengguna, lokasi, proses bisnis, data, dan operasional.
- **Urgency:** seberapa cepat tindakan diperlukan untuk mencegah dampak membesar, dengan mempertimbangkan batas waktu bisnis dan workaround.

Skenario tidak menyediakan Priority Matrix atau SLA resmi OrderTrack. Oleh karena itu, penilaian di bawah merupakan **provisional assessment**, bukan penetapan priority code atau target response/resolution resmi.

## 3. Ringkasan Klasifikasi dan Prioritas

| Ticket | Initial Classification | Provisional Impact | Provisional Urgency | Fokus Penanganan |
|---|---|---|---|---|
| #101 | Service Request / Access Request | Bukan incident impact | Permintaan mendesak, tetapi fulfillment diblokir compliance | Validasi kanal dan otorisasi |
| #102 | Incident | Medium | High | Verifikasi status transaksi dan cegah duplicate transaction |
| #103 | Incident | Medium | High | Pulihkan Confirm Delivery dan kurangi antrean kendaraan |
| #104 | Incident | Medium | Medium | Validasi reset flow dan email delivery |
| #105 | Incident candidate / data accuracy issue | Belum final; potensi Medium | Medium; dapat meningkat jika nilai transaksi terdampak | Validasi harga, periode berlaku, dan dampak transaksi |
| #106 | Incident | Medium sementara; cakupan belum diketahui | High sementara karena closing day | Validasi login/session dan cakupan user |

**Catatan:** Impact dan urgency dapat berubah setelah scope, durasi, workaround, dan dampak aktual dikonfirmasi. Ticket #101 adalah request, bukan incident, sehingga tidak dipaksakan ke matriks prioritas incident.

## 4. Analisis per Tiket

### 4.1 Ticket #101 — Privileged Account Request

**Classification:** Service Request / Access Request.

**Fakta:** Area Sales Manager meminta pembuatan akun Admin Regional dan Discount Approval Access untuk staf baru melalui WhatsApp pribadi. Akses dibutuhkan sebelum meeting pukul 10.00, sedangkan approval form dijanjikan menyusul pada sore hari.

**Assessment:**
- Ini merupakan permintaan akses, bukan gangguan layanan.
- Urgensi meeting tidak menggantikan persyaratan otorisasi.
- Karena permintaan melibatkan high-privilege access, fulfillment tidak boleh dilakukan sebelum persyaratan compliance terpenuhi.

**Keputusan L1:**
1. Jangan membuat akun atau memberikan akses.
2. Arahkan pemohon untuk mengajukan permintaan melalui official ticketing channel.
3. Minta written approval dari System Owner tersedia sebelum akun dibuat.
4. Catat komunikasi awal sesuai prosedur dan pantau kelengkapan permintaan.

**Compliance gate:** Kedua syarat wajib terpenuhi: official ticket dan written approval System Owner sebelum account creation. Approval yang diberikan setelah akun dibuat tidak memenuhi ketentuan.

### 4.2 Ticket #102 — Order Submission Error

**Classification:** Incident.  
**Provisional Impact:** Medium.  
**Provisional Urgency:** High.

**Fakta:** Distributor Bandung mengalami ERR_504 saat Order Submission sejak pukul 08.05. User telah mencoba submit tiga kali, melaporkan stok tidak berkurang dan draft order menghilang. Status transaksi sebenarnya belum terverifikasi.

**Reasoning:** Impact dinilai Medium karena gangguan dilaporkan pada satu distributor dan belum ada bukti seluruh distributor terdampak. Urgency dinilai High karena terjadi pada weekly distributor closing day dan status transaksi belum jelas.

**Risiko utama:**
- Transaksi mungkin belum dibuat, sudah diproses tetapi respons gagal diterima, tersimpan pada status tertentu, atau mengalami partial processing.
- Retry tanpa verifikasi dapat menimbulkan duplicate transaction.
- Ketidakjelasan status order dan stok dapat memengaruhi akurasi operasional closing.

**Keputusan L1:**
1. Jangan meminta user melakukan submit ulang.
2. Kumpulkan timestamp, order/reference ID jika tersedia, screenshot yang disanitasi, dan kronologi percobaan.
3. Periksa status transaksi melalui mekanisme resmi yang tersedia bagi L1.
4. Jika status tidak dapat diverifikasi melalui kewenangan L1, eskalasikan ke L2.
5. Komunikasikan kepada user agar tidak membuat transaksi pengganti sampai status transaksi sebelumnya jelas.

### 4.3 Ticket #103 — Delivery Confirmation Error

**Classification:** Incident.  
**Provisional Impact:** Medium.  
**Provisional Urgency:** High.

**Fakta:** Distributor Surabaya menerima HTTP 504 ketika menjalankan Confirm Delivery. Aplikasi terus loading dan beberapa kendaraan pengiriman sedang mengantre di gudang.

**Reasoning:** Proses konfirmasi pengiriman terganggu dan terdapat dampak operasional langsung berupa antrean kendaraan. Urgency tinggi karena keterlambatan konfirmasi dapat menghambat aktivitas distribusi.

**Keputusan L1:**
1. Catat waktu kejadian, lokasi, proses yang gagal, shipment/reference ID jika tersedia, dan jumlah kendaraan atau transaksi terdampak jika dapat dikonfirmasi.
2. Kumpulkan screenshot yang disanitasi dan langkah yang telah dicoba.
3. Lakukan pemeriksaan awal melalui fungsi atau tools resmi yang tersedia.
4. Eskalasikan kepada L2 jika memerlukan pemeriksaan log, konfigurasi, atau infrastruktur.
5. Jangan menyatakan root cause yang sama dengan Ticket #102 hanya karena keduanya menampilkan HTTP 504.

### 4.4 Ticket #104 — Password Reset Email Not Received

**Classification:** Incident.  
**Provisional Impact:** Medium.  
**Provisional Urgency:** Medium.

**Fakta:** Admin distributor Semarang tidak menerima email Reset Password sejak hari sebelumnya meskipun telah mencoba fitur reset password.

**Investigation lead:** Deployment v2.4 mengubah sender email menjadi `noreply@ordertrack-sys.id`. Perubahan ini relevan untuk diperiksa, tetapi belum terbukti sebagai penyebab.

**Keputusan L1:**
1. Validasi waktu percobaan reset dan alamat email melalui prosedur identitas yang disetujui.
2. Minta user memeriksa folder spam/junk.
3. Tanyakan apakah pengguna lain mengalami masalah serupa.
4. Kumpulkan screenshot yang disanitasi dan detail kejadian.
5. Pemeriksaan mail delivery, mail server logs, filtering, dan allowlisting dilakukan oleh pihak yang memiliki kewenangan; eskalasikan jika di luar akses L1.
6. Jangan meminta password, OTP, reset link, atau token.

### 4.5 Ticket #105 — SKU Price Discrepancy

**Classification:** Incident candidate / data accuracy issue.  
**Provisional Impact:** Belum final; berpotensi Medium.  
**Provisional Urgency:** Medium, dapat meningkat jika nilai transaksi terdampak.

**Fakta:** Harga SKU-992 yang ditampilkan di OrderTrack berbeda dari monthly catalog. Dampak terhadap nilai transaksi belum diketahui.

**Validasi yang diperlukan:**
- Harga pada monthly catalog dan sumber referensi yang disetujui business/data owner.
- Harga yang ditampilkan di aplikasi.
- Periode efektif harga.
- Cakupan SKU/lokasi/pengguna terdampak.
- Apakah perbedaan hanya pada tampilan atau juga memengaruhi nilai transaksi.

**Keputusan L1:**
1. Kumpulkan bukti harga dan periode berlaku dari sumber resmi yang dapat diakses.
2. Validasi nilai yang tampil dan dampak transaksi melalui mekanisme resmi.
3. Jangan menganggap database sebagai sumber kebenaran atau mengakses production database tanpa otorisasi.
4. Jangan mengubah master data/production data.
5. Eskalasikan kepada pihak data/application yang berwenang jika perlu pemeriksaan sinkronisasi atau sumber data.

Jika nilai transaksi benar tetapi tampilan berbeda, dokumentasikan sebagai isu akurasi tampilan dan validasi scope serta tindak lanjutnya. Jangan langsung mengabaikan atau menutup tiket tanpa verifikasi.

### 4.6 Ticket #106 — Invalid Session / Token Expired

**Classification:** Incident.  
**Provisional Impact:** Medium sementara; cakupan belum diketahui.  
**Provisional Urgency:** High sementara karena terjadi pada closing day.

**Fakta:** Admin distributor Medan tidak dapat login dan menerima Invalid Session / Token Expired meskipun melaporkan menggunakan password yang benar. Rekan kerja di lokasi yang sama mengalami HTTP 504 ketika melakukan Order Submission.

**Investigation lead:** Perubahan login session mechanism pada v2.4 relevan untuk diperiksa, tetapi bukan confirmed root cause.

**Keputusan L1:**
1. Validasi waktu kejadian, akun melalui prosedur resmi, perangkat/browser, kemampuan reproduksi, dan jumlah user terdampak.
2. Kumpulkan screenshot yang disanitasi dan request/reference ID jika ditampilkan.
3. Catat gejala HTTP 504 rekan kerja sebagai gejala/tiket terpisah dengan waktu, proses, dan evidence sendiri.
4. Catat kemungkinan korelasi untuk investigasi, tanpa menyimpulkan root cause bersama.
5. Eskalasikan kepada L2 jika memerlukan pemeriksaan session/authentication logs, konfigurasi, atau technical logs.
6. Jangan meminta password, OTP, atau session token dan jangan mengubah konfigurasi production.

## 5. Pertimbangan Korelasi dan Penanganan Bersama
Ticket #102, #103, dan gejala HTTP 504 yang dialami rekan kerja pada konteks #106 dapat dipertimbangkan untuk investigasi korelasi. Namun:
- Setiap tiket tetap menyimpan kronologi, reporter, proses terdampak, evidence, dan business impact masing-masing.
- HTTP 504 pada proses berbeda tidak membuktikan root cause sama.
- Pengelompokan parent/major incident mengikuti kriteria dan prosedur organisasi.
- Ticket #104 dan #106 memiliki investigation lead yang berbeda terkait perubahan v2.4.
- Deployment v2.4 tidak boleh dinyatakan sebagai root cause sebelum dibuktikan.

## 6. Prinsip Prioritization dan Compliance
1. Prioritas ditentukan berdasarkan impact dan urgency, bukan semata-mata error code atau tekanan pemohon.
2. Provisional priority harus diperbarui ketika cakupan dan dampak aktual diketahui.
3. Tidak ada SLA atau response/resolution target yang ditetapkan karena dokumen SLA OrderTrack tidak tersedia.
4. High-privilege access tidak boleh dipenuhi tanpa official ticket dan written System Owner approval sebelum account creation.
5. L1 hanya melakukan pemeriksaan melalui tools dan akses resmi.
6. Lindungi kredensial dan data sensitif pengguna.
7. Jangan meminta retry transaksi sebelum status sebelumnya diverifikasi.

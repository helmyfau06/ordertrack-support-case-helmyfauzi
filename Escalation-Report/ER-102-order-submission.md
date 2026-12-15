# Escalation Report — ER-102: Order Submission Error

## 1. Ticket Information

| Attribute | Detail |
|---|---|
| Ticket ID | #102 |
| Received Time | Monday, 08:20 |
| Channel | Support Portal |
| Reporter | Bandung Distributor Admin |
| Affected Process | Order Submission |
| Reported Error | ERR_504 |
| Reported Occurrence | Since 08:05 |
| Application | OrderTrack v2.4 |
| Initial Classification | Incident |
| Provisional Impact | Medium |
| Provisional Urgency | High |

*Impact dan urgency bersifat provisional, mengacu pada [01-prioritization-compliance.md](../01-prioritization-compliance.md). Bukan priority code atau SLA resmi.*

## 2. Incident Summary

Admin distributor Bandung melaporkan ERR_504 ketika melakukan Order Submission sejak pukul 08:05. User menyampaikan telah mencoba submit tiga kali. Menurut laporan user, stok tidak berkurang dan draft order menghilang. **Status transaksi belum terverifikasi**: belum diketahui apakah order tidak terbentuk, berhasil diproses tetapi response gagal diterima, tersimpan dengan status tertentu, atau mengalami partial processing.

## 3. Business Impact

- Proses pembuatan order pada distributor Bandung terganggu.
- Status order dan perubahan stok belum jelas.
- Ada risiko duplicate transaction jika user melakukan submit ulang sebelum status transaksi sebelumnya dipastikan.
- Kejadian berlangsung pada weekly distributor closing day sehingga koordinasi perlu dilakukan cepat.
- Cakupan dampak di luar laporan distributor Bandung belum diketahui.

## 4. Facts & Observations

### Facts dari skenario
- Laporan diterima pukul 08:20 melalui Support Portal.
- ERR_504 dilaporkan terjadi sejak pukul 08:05.
- User melaporkan tiga percobaan submit.
- User menyatakan stok tidak berkurang dan draft order menghilang.
- OrderTrack v2.4 di-deploy pada Minggu pukul 22:00.

### Observations
Belum tersedia hasil pemeriksaan aktual terhadap status order, stok, application log, atau transaction processing. Pernyataan mengenai stok dan draft merupakan laporan user, bukan hasil verifikasi teknis.

## 5. Initial L1 Assessment

- Konfirmasi kronologi dan waktu setiap percobaan submit, termasuk timezone.
- Minta order/reference ID atau correlation/reference number jika ditampilkan aplikasi.
- Periksa status order melalui mekanisme resmi yang tersedia bagi L1.
- Konfirmasi status stok hanya melalui tampilan atau kanal resmi yang dapat diakses L1.
- Kumpulkan screenshot tersanitasi dan langkah kejadian.
- Tanyakan apakah distributor atau user lain mengalami gejala serupa.
- Jangan meminta user melakukan submit ulang sampai status transaksi sebelumnya diverifikasi.

## 6. Evidence & Findings

| Evidence | Status |
|---|---|
| User report: ERR_504 | Tersedia dalam skenario |
| Tiga percobaan submit | Dilaporkan user |
| Stok tidak berkurang | Dilaporkan user; belum diverifikasi |
| Draft order menghilang | Dilaporkan user; belum diverifikasi |
| Exact timestamp tiap percobaan | Belum tersedia |
| Order/reference ID | Belum tersedia |
| Screenshot tersanitasi | Belum tersedia |
| Transaction/application logs | Belum tersedia untuk L1 |

## 7. Data Integrity & Safety Considerations

Status transaksi harus dipastikan sebelum tindakan pemulihan. Kemungkinan: order tidak terbentuk; order terbentuk tetapi response tidak diterima; order tersimpan dengan status tertentu; atau partial processing. Risiko utama adalah duplicate order atau ketidaksesuaian status order dan stok. Jangan menyimpulkan stok aman hanya karena user melaporkan stok tidak berkurang.

## 8. Suspected Cause / Investigation Leads

- Kegagalan request/response pada proses Order Submission.
- Timeout pada komponen atau dependency yang terlibat.
- Status transaksi setelah tiga percobaan submit.
- Kemungkinan pola waktu/komponen yang sama dengan #103 dan gejala tambahan di lokasi #106.
- Kesamaan error tidak otomatis membuktikan penyebab yang sama.

Belum ada confirmed root cause berdasarkan informasi skenario.

## 9. L2 / Resolver Group Investigation Request

- Verifikasi status pemrosesan setiap percobaan menggunakan reference ID dan timestamp.
- Pastikan apakah order terbentuk, tersimpan, gagal, atau mengalami partial processing.
- Periksa application/transaction logs sesuai akses dan prosedur.
- Validasi konsistensi status order dan stok melalui mekanisme berwenang.
- Evaluasi pola teknis dengan #103 dan laporan tambahan #106.
- Berikan arahan aman kepada L1 mengenai pemulihan setelah status transaksi diketahui.

## 10. Required Information & Handover

- Exact timestamp dan timezone untuk ketiga percobaan.
- Order/reference ID atau correlation ID.
- Screenshot ERR_504 yang telah disanitasi.
- Status order dan stok dari kanal resmi, jika tersedia.
- Langkah reproduksi dan apakah masalah masih berlangsung.
- Jumlah user/order lain yang terdampak.

**Handover:** Prioritas awal adalah memastikan status transaksi dan mencegah retry yang berpotensi menghasilkan duplicate order. Root cause belum dapat ditetapkan dari informasi skenario.

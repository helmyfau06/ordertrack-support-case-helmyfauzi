# Escalation Report — ER-105: SKU Price Discrepancy

## 1. Ticket Information

| Attribute | Detail |
|---|---|
| Ticket ID | #105 |
| Received Time | Monday, 08:25 |
| Channel | Support Portal |
| Reporter | Bekasi Warehouse Staff |
| Affected Item | SKU-992 |
| Affected Process | Product Price Display / Price Validation |
| Reported Issue | Displayed price differs from monthly catalog |
| Application | Latest application update / OrderTrack v2.4 context |
| Initial Classification | Incident candidate / data accuracy issue |
| Provisional Impact | Belum final; berpotensi Medium |
| Provisional Urgency | Medium; dapat meningkat jika nilai transaksi terdampak |

*Impact dan urgency bersifat provisional, mengacu pada [01-prioritization-compliance.md](../01-prioritization-compliance.md). Bukan priority code atau SLA resmi.*

## 2. Incident Summary

Staf gudang Bekasi melaporkan harga SKU-992 yang ditampilkan di OrderTrack berbeda dari monthly catalog, meskipun aplikasi telah menggunakan update terbaru. Belum diketahui apakah perbedaan hanya pada tampilan atau juga memengaruhi nilai transaksi. Sumber harga acuan dan periode efektif perlu divalidasi bersama business/data owner.

## 3. Business Impact

- Pengguna berpotensi menggunakan informasi harga yang tidak sesuai monthly catalog.
- Jika nilai yang salah digunakan dalam transaksi, terdapat risiko ketidakakuratan nilai order atau proses closing.
- Dampak aktual terhadap transaksi belum diketahui.
- Cakupan SKU, user, dan lokasi lain belum diketahui.

## 4. Facts & Observations

### Facts dari skenario
- Laporan diterima pukul 08:25 melalui Support Portal.
- SKU yang dilaporkan adalah SKU-992.
- Harga yang ditampilkan aplikasi berbeda dari monthly catalog.
- User menyebut aplikasi telah menggunakan update terbaru.

### Observations
Belum tersedia nilai harga dari kedua sumber, effective date, bukti transaksi, hasil pemeriksaan master data, atau hasil sinkronisasi. Belum dapat ditentukan source of truth hanya dari informasi skenario.

## 5. Initial L1 Assessment

- Minta nilai harga yang tampil dan nilai pada monthly catalog.
- Pastikan effective date dan versi katalog.
- Minta lokasi, waktu pemeriksaan, dan screenshot tersanitasi.
- Konfirmasi apakah perbedaan terjadi pada SKU-992 saja atau SKU lain juga.
- Pastikan apakah harga berbeda hanya pada tampilan atau telah digunakan dalam transaksi melalui mekanisme resmi.
- Koordinasikan validasi sumber harga dengan business/data owner.
- Jangan mengubah master data/harga production atau query langsung ke production database tanpa kewenangan.

## 6. Evidence & Findings

| Evidence | Status |
|---|---|
| User report: harga SKU-992 berbeda | Tersedia dalam skenario |
| Harga pada aplikasi | Belum diberikan |
| Harga pada monthly catalog | Belum diberikan |
| Effective date / periode katalog | Belum diberikan |
| Screenshot tersanitasi | Belum tersedia |
| Contoh transaksi terdampak | Belum tersedia |
| Master data/synchronization check | Belum tersedia dalam skenario |

## 7. Data Integrity & Safety Considerations

Pastikan apakah perbedaan hanya pada tampilan atau nilai harga transaksi juga berbeda. Jangan mengubah harga/master data sebelum sumber acuan, otorisasi, dan dampaknya dipastikan. Jangan menyatakan data transaksi salah sebelum verifikasi.

## 8. Suspected Cause / Investigation Leads

- Perbedaan effective date atau periode katalog.
- Perbedaan sumber/master data.
- Keterlambatan atau kegagalan sinkronisasi.
- Perbedaan antara harga tampilan dan harga yang digunakan dalam transaksi.
- Semua merupakan investigation leads, bukan kesimpulan.

Belum ada confirmed root cause berdasarkan informasi skenario.

## 9. L2 / Resolver Group Investigation Request

- Pastikan sumber harga resmi SKU-992 pada tanggal kejadian.
- Validasi effective period dan versi monthly catalog.
- Periksa kesesuaian data tampilan dengan sumber resmi melalui akses berwenang.
- Periksa status sinkronisasi/pembaruan data jika relevan.
- Tentukan apakah nilai transaksi terdampak atau perbedaan hanya pada tampilan.
- Berikan arahan kepada L1 mengenai komunikasi dan tindak lanjut.

## 10. Required Information & Handover

- Harga yang tampil di OrderTrack.
- Harga monthly catalog dan versi/periodenya.
- Effective date.
- Timestamp pemeriksaan dan lokasi.
- Screenshot tersanitasi.
- Contoh transaction/reference ID jika harga sudah digunakan dalam transaksi.
- SKU lain yang mungkin terdampak.

**Handover:** Fokus awal adalah memvalidasi sumber harga dan menentukan apakah ketidaksesuaian memengaruhi transaksi. Root cause dan dampak data belum dapat ditetapkan dari informasi skenario.

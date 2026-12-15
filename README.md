# OrderTrack v2.4 — Application Support Technical Test

## 1. Project Overview

Repository ini berisi hasil pengerjaan Technical Test untuk posisi **L1 Application Support**, menggunakan studi kasus aplikasi internal OrderTrack v2.4.

Dokumentasi disusun berdasarkan skenario gangguan operasional dan permintaan layanan yang diterima oleh tim Application Support pada hari Senin, bertepatan dengan aktivitas weekly distributor closing.

Fokus utama pengerjaan adalah melakukan analisis awal terhadap tiket, menentukan prioritas penanganan, mempertimbangkan aspek compliance, serta menyusun laporan eskalasi yang dapat digunakan sebagai dasar tindak lanjut oleh tim terkait.

## 2. Case Background

OrderTrack merupakan aplikasi operasional yang digunakan oleh distributor untuk mendukung aktivitas:

- Order Submission.
- Stock Management.
- Delivery Confirmation.

Struktur dukungan aplikasi mengikuti alur:

**End User → L1 Application Support → L2 IT Client → L3 Developer**

Dalam skenario ini, terdapat enam tiket yang diterima hampir bersamaan setelah deployment OrderTrack v2.4.

Tiket mencakup permintaan privileged access, gangguan transaksi, delivery confirmation, password reset, ketidaksesuaian harga produk, dan masalah session login.

## 3. Objectives

Pengerjaan technical test ini bertujuan untuk menunjukkan kemampuan dalam:

1. Melakukan klasifikasi dan prioritization tiket berdasarkan karakteristik masalah, impact, dan urgency.
2. Mengidentifikasi dampak gangguan terhadap aktivitas operasional bisnis.
3. Menerapkan prinsip ITSM dalam penanganan Incident dan Service Request.
4. Mempertimbangkan aspek Digital Compliance dan keamanan akses.
5. Melakukan initial triage sesuai batas kewenangan L1.
6. Menyusun escalation report yang terstruktur dan dapat ditindaklanjuti oleh L2.
7. Menyusun panduan operasional yang mudah dipahami pengguna nonteknis.

## 4. Repository Structure

```text
ordertrack-support-case/
│
├── README.md
│
├── 01-prioritization-compliance.md
│
├── Escalation-Report/
│   ├── index.md
│   ├── ER-102-order-submission.md
│   ├── ER-103-delivery-confirmation.md
│   ├── ER-104-password-reset.md
│   ├── ER-105-sku-price-discrepancy.md
│   └── ER-106-invalid-session.md
│
└── 03-user-guide.md
```

## 5. Deliverables & Documentation

### 5.1 Prioritization, Reasoning & Compliance

File: [`01-prioritization-compliance.md`](01-prioritization-compliance.md)

Dokumen ini menjelaskan analisis terhadap keenam tiket, meliputi:

- Ticket classification.
- Impact and urgency assessment.
- Prioritization reasoning.
- Business impact.
- Initial handling decision.
- Digital Compliance considerations.
- Privileged access decision untuk Ticket #101.

### 5.2 Escalation Reports

Folder: [`Escalation-Report/`](Escalation-Report/index.md)

Dokumen ini berisi laporan eskalasi individual untuk tiket yang membutuhkan investigasi teknis atau koordinasi dengan resolver group terkait.

Setiap laporan menggunakan struktur yang konsisten dan mencakup:

- Incident information and summary.
- Business impact.
- Facts and observations.
- Initial L1 assessment.
- Evidence and findings.
- Data integrity and safety considerations.
- Suspected cause / investigation leads.
- L2 investigation request.
- Required information and handover.

Laporan individual:

| Ticket | Issue | Documentation |
|---|---|---|
| #102 | Order Submission Error | [ER-102](Escalation-Report/ER-102-order-submission.md) |
| #103 | Delivery Confirmation Error | [ER-103](Escalation-Report/ER-103-delivery-confirmation.md) |
| #104 | Password Reset Email Not Received | [ER-104](Escalation-Report/ER-104-password-reset.md) |
| #105 | SKU Price Discrepancy | [ER-105](Escalation-Report/ER-105-sku-price-discrepancy.md) |
| #106 | Invalid Session / Token Expired | [ER-106](Escalation-Report/ER-106-invalid-session.md) |

Ticket #101 tidak memiliki escalation report teknis individual karena merupakan privileged access request yang membutuhkan pemenuhan persyaratan otorisasi sebelum dapat diproses. Keputusan penanganannya dijelaskan dalam dokumen Prioritization & Compliance.

### 5.3 User Guide

File: [`03-user-guide.md`](03-user-guide.md)

Dokumen ini menyediakan panduan operasional dasar bagi pengguna OrderTrack, meliputi:

- Login.
- Password Reset.
- Order Submission.
- Confirm Delivery.
- Price discrepancy reporting.
- Initial troubleshooting.
- Informasi yang perlu disiapkan ketika menghubungi Application Support.
- Hal yang perlu dihindari ketika status transaksi belum terverifikasi.

## 6. Working Principles

Seluruh analisis dan dokumentasi disusun dengan prinsip berikut:

**1. Evidence-Based Assessment**

Setiap keputusan didasarkan pada informasi yang tersedia. Fakta, observasi, hipotesis, dan confirmed root cause dibedakan secara jelas.

**2. L1 Scope of Authority**

Penanganan L1 dibatasi pada ticket handling, initial triage, operational troubleshooting, user communication, documentation, dan escalation.

Pemeriksaan lanjutan terhadap infrastructure, configuration, production logs, database, atau source code dilakukan oleh tim yang memiliki akses dan kewenangan sesuai prosedur.

**3. Data Integrity**

Status transaksi harus diverifikasi sebelum pengguna diminta mengulangi proses yang berpotensi menimbulkan duplicate transaction atau ketidaksesuaian data.

**4. Security & Compliance**

Permintaan akses dengan privilese tinggi harus memenuhi persyaratan approval. Informasi autentikasi dan data sensitif harus dilindungi selama proses troubleshooting dan dokumentasi.

**5. Clear Escalation Handover**

Setiap escalation report harus memberikan konteks, dampak, evidence, informasi yang masih dibutuhkan, dan permintaan investigasi yang jelas kepada tim penerima.

**6. Scope & Limitations**

Dokumentasi ini merupakan hasil analisis awal berdasarkan skenario technical test yang diberikan.

Tidak terdapat klaim bahwa pemeriksaan langsung terhadap production environment, database, infrastructure, application logs, atau source code telah dilakukan.

Penyebab gangguan belum dapat dinyatakan sebagai confirmed root cause apabila belum didukung oleh hasil investigasi dan evidence yang memadai.

Penilaian impact dan urgency merupakan assessment awal berdasarkan informasi skenario, bukan pengganti SLA atau priority matrix resmi organisasi.

**7. Closing Statement**

Repository ini disusun sebagai dokumentasi pendekatan kerja L1 Application Support dalam menangani laporan gangguan dan permintaan layanan secara sistematis, dengan mempertimbangkan kebutuhan operasional, batas kewenangan, keamanan informasi, integritas data, serta efektivitas proses eskalasi.
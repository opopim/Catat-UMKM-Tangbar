# Catat-UMKM-Tangbar
Aplikasi SIAP UMKM mengintegrasikan pembukuan SAK EMKM dan kalkulator pajak otomatis sesuai PP 20/2026. Menggunakan teknologi awam berbasis AI (OpenClaw), Supabase, dan FastAPI dengan anggaran Rp0. Dilengkapi fitur unduh CSV untuk e-Form SPT guna meningkatkan kepatuhan Wajib Pajak di KPP Pratama Tangerang Barat.

# SIAP UMKM (Sistem Integrasi Akuntansi-Pajak UMKM)

[![DJP Inovasi](https://img.shields.io/badge/DJP-Inovasi%20Lokal-blue)](https://www.pajak.go.id)
[![Aturan Pajak](https://img.shields.io/badge/Regulasi-PP%2020%20Tahun%202026-orange)]()
[![Standar Akuntansi](https://img.shields.io/badge/Akuntansi-SAK%20EMKM-green)]()
[![Infrastruktur](https://img.shields.io/badge/Anggaran-Rp0%20(Free%20Tier)-brightgreen)]()

**SIAP UMKM** adalah sebuah proyek inovasi lokal yang dirancang khusus untuk menjembatani kesulitan pelaku UMKM dalam menyelenggarakan pembukuan standar sekaligus memenuhi kewajiban perpajakan secara mandiri. Aplikasi ini mengintegrasikan pencatatan keuangan berbasis **SAK EMKM** dengan kalkulator pajak otomatis yang patuh pada regulasi terbaru **PP Nomor 20 Tahun 2026**.

---

## 🚀 Fitur Unggulan

*   **Pencatatan Cepat & Minimalis (Mobile-First):** Antarmuka responsif yang dirancang menggunakan Tailwind CSS agar sangat ramah dibuka melalui *smartphone* Wajib Pajak.
*   **Double-Entry Ledger Otomatis:** Menghilangkan istilah rumit akuntansi (Debit/Kredit) di sisi pengguna. Sistem otomatis menjurnal transaksi secara berpasangan di latar belakang.
*   **Tax Engine PP 20/2026:** Kalkulator pintar yang melacak omzet kumulatif tahun berjalan secara *real-time*:
    *   **Orang Pribadi (OP):** Mengakomodasi otomatisasi fasilitas PTKP Omzet hingga Rp500 Juta per tahun.
    *   **Badan (PT/CV):** Menghitung tarif PPh Final 0,5% sejak Rupiah pertama tanpa PTKP.
    *   **Threshold Alert:** Otomatis mendeteksi ambang batas Rp4,8 Miliar untuk mempersiapkan migrasi ke skema Tarif Umum Pasal 31E di tahun buku berikutnya.
*   **Pusat Unduh Dokumen SPT:** Fitur ekspor satu klik untuk menghasilkan file rekapitulasi bulanan berformat `.CSV` (siap unggah ke e-Form DJP Online) serta draf Paket Laporan Keuangan Tahunan (Neraca & Laba Rugi).
*   **OpenClaw AI Integration Ready:** Menyediakan kompartemen jendela percakapan terapung (*floating chat box*) yang siap dihubungkan dengan kerangka kerja agen kecerdasan buatan otonom.

---

## 🏗️ Arsitektur Teknologi (Rp0 Budget Stack)

Proyek ini dibangun memanfaatkan ekosistem berbasis *cloud free-tier* terintegrasi demi mengeliminasi kebutuhan anggaran operasional awal:

1.  **Frontend Dashboard:** React.js / TypeScript, Tailwind CSS, Lucide Icons, & Recharts (Didesain via Bolt.new / v0.dev).
2.  **Database Relasional:** Supabase PostgreSQL (Menyimpan data `transaksi_induk`, `jurnal_pembukuan`, dan master `bagan_akun`).
3.  **Backend API Engine:** Python FastAPI (Mengendalikan logika penjurnalan otomatis dan aturan kalkulasi perpajakan).
4.  **Autonomous Agent:** OpenClaw Framework & Google AI Studio (Gemini API) untuk memproses teks/suara transaksi menjadi data terstruktur.

---

## 🗄️ Skema Database & Struktur Akun

Aplikasi ini menggunakan basis data relasional PostgreSQL di Supabase dengan bagan akun (COA) SAK EMKM yang ramping:
*   `1101` Kas dan Setara Kas
*   `1102` Piutang Usaha
*   `1103` Persediaan
*   `1201` Aset Tetap - Peralatan
*   `4100` Pendapatan Usaha (Omzet - Jantung Parameter Pajak)
*   `5300` Beban Pajak Penghitungan (PP 20/2026)

---

## 💻 Cara Menjalankan Proyek Secara Lokal

1. Clone repositori ini:
```bash
   git clone [https://github.com/opopim/siap-umkm.git](https://github.com/opopim/siap-umkm.git)

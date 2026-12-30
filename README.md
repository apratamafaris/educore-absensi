<p align="center"><img src="assets/logo.png" alt="Logo EduCore" width="260"></p>

# EduCore — Absensi Gerbang & Jager OSIS

Prototipe web untuk mencatat kehadiran dan pelanggaran tata tertib di gerbang sekolah memakai kartu lanyard QR, sebagai pengganti pencatatan dengan pulpen dan kertas.

## Fitur

**Portal Jager OSIS** (`jager.html`)
- Pindai QR lewat kamera, input NIS manual, atau simulasi
- Penandaan terlambat (di atas pukul 07.00) dan daftar pelanggaran
- Rekap khusus hari ini

**Dashboard Operator** (`operator.html`)
- Kelola data siswa dan nama sekolah
- Cetak atau unduh kartu CR80 (85,6 × 54 mm, PNG 300 DPI)
- Arsip lintas hari, filter, pencarian, dan ekspor CSV

## Teknologi
HTML, CSS, JavaScript, [html5-qrcode](https://github.com/mebjas/html5-qrcode) 2.3.8, [qrcodejs](https://github.com/davidshimjs/qrcodejs) 1.0.0, dan `localStorage`.

## Menjalankan di Perangkat Sekolah
1. Di halaman GitHub, klik **Code → Download ZIP**.
2. Ekstrak, lalu simpan semua berkas dalam satu folder.
3. Buka `index.html` di Chrome. Gunakan peramban yang sama untuk portal Jager dan operator agar datanya tersambung.

Internet masih diperlukan untuk memuat pustaka QR.

## Keterbatasan
- Ini demo: data tersimpan di peramban masing-masing perangkat dan tidak tersinkron antarperangkat.
- Password Dashboard Operator hanya diperiksa di peramban, sehingga bukan pengamanan yang sesungguhnya.

## Rencana Pengembangan
- [ ] Penyimpanan awan dan sinkronisasi antarperangkat
- [ ] Login petugas dan operator yang diverifikasi server

## Tim
- Faris Alghazi Pratama
- Ocktavian Tri Fachrozan

XII TKJ 1, SMK Handayani Banjaran. Disusun dalam Praktik Kerja Lapangan di PT Inti Konten Indonesia (INTENS).

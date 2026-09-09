
# 📱 Rukun Tetangga (RT) Smart Security & Management Application

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://android.com)
[![Language](https://img.shields.io/badge/Language-Java-ED8B00?style=flat-square&logo=java&logoColor=white)](https://www.java.com)
[![IDE](https://img.shields.io/badge/IDE-Android%20Studio-3DDC84?style=flat-square&logo=android-studio&logoColor=white)](https://developer.android.com/studio)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

Aplikasi **Rukun Tetangga (RT) Smart Security & Management** adalah solusi platform mobile native berbasis Android yang dirancang khusus untuk mendigitalisasi, mengotomatisasi, dan mengintegrasikan seluruh aspek manajemen administrasi serta sistem keamanan lingkungan di tingkat Rukun Tetangga. 

Proyek ini mentransformasikan rancangan desain UI/UX high-fidelity dari **Figma** ke dalam komponen native Android menggunakan bahasa pemrograman **Java** dan struktur layout XML yang sepenuhnya responsif. Proyek ini dikembangkan sebagai bagian dari pemenuhan tugas **Praktikum Pemrograman Mobile**.

---

## 📌 1. Latar Belakang & Analisis Masalah

Sistem pengelolaan lingkungan Rukun Tetangga (RT) konvensional saat ini masih sangat bergantung pada proses manual, yang sering kali menimbulkan beberapa kendala krusial:
* **Keterlambatan Informasi:** Pengumuman, surat edaran, atau agenda warga sering kali terlambat diterima karena penyebaran informasi dari pintu ke pintu atau papan pengumuman fisik.
* **Respon Keamanan yang Lambat:** Ketika terjadi situasi darurat (pencurian, kebakaran, atau gangguan keamanan), warga kesulitan melakukan pelaporan instan secara terstruktur ke petugas keamanan (satpam) atau pengurus RT.
* **Arsip Data Tidak Terpusat:** Data pelaporan warga, catatan riwayat kejadian, serta administrasi dasar sering kali tercecer karena belum terdokumentasi dalam sistem basis data digital yang rapi.

### Solusi yang Ditawarkan
Aplikasi ini hadir sebagai jawaban atas permasalahan tersebut dengan menyediakan sistem informasi terpusat dan fitur *Emergency Reporting System* (Sistem Laporan Darurat) yang dapat diakses dalam genggaman tangan warga, mewujudkan lingkungan yang aman, transparan, dan modern.

---

## 🚀 2. Fitur Utama Aplikasi secara Mendalam

Aplikasi ini mengintegrasikan fungsi manajemen informasi dan modul keamanan terpadu:

### A. Modul Entry & Splash Screen
* **Seamless Initialization:** Dilengkapi dengan layar pembuka (*Splash Screen*) dinamis yang memuat aset visual dan memeriksa status sesi pengguna (*session state*) di latar belakang sebelum mengarahkan ke dashboard.
* **Brand Identity Integration:** Menampilkan logo dan identitas visual aplikasi yang selaras dengan rancangan Figma asli.

### B. Dashboard Interaktif (Core Navigation Hub)
* **Dynamic Grid Layout:** Menggunakan arsitektur `GridLayout` dan komponen `CardView` untuk menyajikan menu navigasi yang intuitif, bersih, dan meminimalkan jumlah ketukan (*taps*) pengguna.
* **Quick Stats Summary:** Menampilkan ringkasan informasi cepat di bagian atas dashboard untuk menyambut warga secara personal.

### C. Sistem Pelaporan Keamanan Darurat (Panic Button & Report Form)
* **Real-time Reporting Form:** Formulir pelaporan terstruktur yang memungkinkan warga menginput judul kejadian, kronologi singkat, kategori urgensi (Tinggi, Sedang, Rendah), serta lokasi kejadian.
* **Instant Safety Notification System:** Rancangan alur pelaporan yang dirancang untuk meneruskan data secara instan kepada pengurus RT dan pos keamanan terdekat.

### D. Manajemen Pengumuman & Agenda Warga
* **Optimized RecyclerView Feed:** Menggunakan komponen `RecyclerView` berkinerja tinggi untuk menampilkan daftar (feed) pengumuman terbaru, surat edaran digital, dan agenda kegiatan kerja bakti atau rapat RT.
* **Detail View Expansion:** Setiap item pengumuman dapat diklik untuk membuka halaman detail yang menyajikan deskripsi lengkap secara komprehensif.

### E. Profil Warga & Validasi Data
* **User Identity Profile:** Menampilkan informasi biodata dasar warga yang terautentikasi (Nama, No. Rumah, Status Warga) untuk memastikan bahwa hanya warga sah yang dapat menggunakan layanan keamanan lingkungan.

---

## 🛠️ 3. Arsitektur Kode & Spesifikasi Teknis

Aplikasi ini dibangun menggunakan standar pengembangan Android modern dengan spesifikasi sebagai berikut:

### Spesifikasi Komponen Utama
* **Minimum SDK:** API Level 21 (Android 5.0 Lollipop) — Menjamin kompatibilitas hingga >98% perangkat Android yang aktif di pasar.
* **Target SDK:** API Level 34 (Android 14) — Memastikan aplikasi memenuhi standar keamanan dan izin (*permissions*) terbaru dari Google Play Store.
* **Bahasa Pemrograman:** Java (JDK 11 / 17 kompatibel).
* **Namespace / Package Name:** `com.mantap.rukun_tetangga`
* **Desain UI/UX Base:** Figma Translasi Presisi (Menggunakan teknik optimasi tata letak XML tanpa *hardcoded* ukuran demi menjaga responsivitas multi-screen).

### Komponen Arsitektur Layout XML yang Digunakan
1. **`ConstraintLayout`:** Digunakan sebagai struktur root di hampir semua layout untuk mereduksi hierarki view (*view hierarchy flattening*) guna meningkatkan performa rendering layar.
2. **`RecyclerView`:** Berpasangan dengan *ViewHolder Pattern* untuk mengelola memori secara efisien saat menampilkan daftar pengumuman yang panjang.
3. **`CardView`:** Memberikan efek elevasi bayangan (*shadow elevation*) modern dan sudut tumpul (*corner radius*) pada setiap menu di Dashboard.

---

### Tampilan Page' dari Keamanan RT
1. Splash Screen
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/6c400dc8-000b-41e7-a3f3-7b58c377f16b" />
2. Form Login
   <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/316a6cb1-a1a8-4525-be40-95390099f1bd" />
3. Dashboard
   <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/8cf6f83b-cb98-4d80-9279-f9177cfd0426" />
4. Page Laporan
   <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/fe6e406c-8731-4868-99fb-27da373e51cf" /> 
5. Page Pengumuman
   <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/bf005f24-2d79-4095-b9bf-4e2b76026cf6" />
6. Page No Kontak Orang Penting di RT tersebut
   <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/59ba4a9a-f6b6-4948-a217-de89336685b4" />

   

## 📂 4. Struktur Direktori Proyek Lengkap

Berikut adalah pemetaan pohon direktori (*directory tree*) dari proyek aplikasi ini pada modul `app/src/main/`:

```text
app/src/main/
├── AndroidManifest.xml               # Manifest utama aplikasi (Izin, Deklarasi Activity)
├── java/
│   └── com/
│       └── mantap/
│           └── rukun_tetangga/
│               ├── activity/
│               │   ├── MainActivity.java            # Router utama aplikasi
│               │   ├── SplashActivity.java          # Handler loading & branding screen
│               │   ├── DashboardActivity.java       # Menu utama navigasi grid
│               │   ├── PelaporanActivity.java       # Formulir pelaporan keamanan warga
│               │   └── DetailPengumumanActivity.java# Halaman detail baca pengumuman RT
│               ├── adapter/
│               │   ├── PengumumanAdapter.java       # Adapter penghubung data ke RecyclerView
│               │   └── MenuDashboardAdapter.java    # Adapter untuk item layout grid dashboard
│               ├── model/
│               │   ├── Laporan.java                 # POJO / Blueprint data laporan warga
│               │   └── Pengumuman.java              # POJO / Blueprint data informasi & agenda
│               └── utils/
│                   └── Constants.java               # Konfigurasi variabel global & string key
└── res/
    ├── drawable/                     # Aset gambar, ikon, dan background vektor (SVG ekspor dari Figma)
    ├── layout/                       # File tata letak antarmuka XML
    │   ├── activity_splash.xml
    │   ├── activity_dashboard.xml
    │   ├── activity_pelaporan.xml
    │   ├── activity_detail_pengumuman.xml
    │   ├── item_pengumuman.xml       # Desain baris custom untuk RecyclerView
    │   └── item_menu_dashboard.xml   # Desain item custom untuk GridView/CardView
    ├── values/
    │   ├── colors.xml                # Manajemen palet warna terpusat sesuai tema Figma
    │   ├── strings.xml               # Lokalisasi dan manajemen teks aplikasi
    │   └── themes.xml                # Pengaturan tema global (Style, NoActionBar, dll)
    └── mipmap/                       # Ikon peluncur aplikasi (App Launcher Icons



---

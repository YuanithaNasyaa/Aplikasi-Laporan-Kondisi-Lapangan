# 📋 Aplikasi Laporan Kondisi Lapangan

Aplikasi **Laporan Kondisi Lapangan** merupakan aplikasi mobile berbasis **React Native dan Expo** yang digunakan untuk mencatat, melihat, mengubah, dan menghapus laporan kondisi lapangan. Aplikasi ini menggunakan **SQLite** sebagai penyimpanan database lokal sehingga dapat digunakan tanpa koneksi internet.

## ✨ Fitur Aplikasi

- **Tambah Laporan (Create)** – Menambahkan laporan kondisi lapangan dengan informasi lokasi, status kondisi, dan catatan.
- **Lihat Laporan (Read)** – Menampilkan seluruh laporan yang telah tersimpan, dengan laporan terbaru berada di urutan paling atas.
- **Edit Laporan (Update)** – Mengubah informasi laporan yang sudah tersimpan.
- **Hapus Laporan (Delete)** – Menghapus laporan dengan dialog konfirmasi sebelum data dihapus.
- **Tanggal Otomatis** – Tanggal dan waktu laporan tercatat secara otomatis.
- **Badge Status** – Menampilkan status kondisi menggunakan warna berbeda:
  - 🟢 **Aman**
  - 🟠 **Perlu Perbaikan**
  - 🔴 **Bahaya**
- **Database Lokal** – Data disimpan menggunakan SQLite di perangkat sehingga aplikasi dapat digunakan secara offline.

## 🛠️ Teknologi yang Digunakan

- React Native
- Expo SDK 58
- Expo Router
- TypeScript
- expo-sqlite
- SQLite

## 📁 Struktur Proyek

```text
Aplikasi-Laporan-Kondisi-Lapangan/
│
├── app/
│   ├── _layout.tsx
│   └── index.tsx
│
├── database.ts
├── app.json
├── package.json
├── tsconfig.json
└── README.md
```

## 🗄️ Struktur Database

Database yang digunakan bernama `laporan_lapangan.db` dengan tabel `laporan`.

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | INTEGER | Primary Key, Auto Increment |
| lokasi | TEXT | Nama lokasi atau titik pantau |
| kondisi | TEXT | Aman, Perlu Perbaikan, atau Bahaya |
| deskripsi | TEXT | Catatan atau keterangan temuan |
| tanggal | TEXT | Waktu laporan dibuat |

## ⚙️ Cara Instalasi dan Menjalankan Aplikasi

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/Aplikasi-Laporan-Kondisi-Lapangan.git
```

### 2. Masuk ke Folder Proyek

```bash
cd Aplikasi-Laporan-Kondisi-Lapangan
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Install Paket Expo

```bash
npx expo install expo-router expo-sqlite expo-linking expo-constants expo-status-bar react-native-safe-area-context react-native-screens
```

### 5. Jalankan Aplikasi

```bash
npx expo start
```

### 6. Buka Aplikasi di HP

- Pastikan laptop dan HP terhubung ke jaringan Wi-Fi yang sama.
- Buka aplikasi **Expo Go** di HP.
- Scan QR Code yang muncul di terminal atau browser.
- Tunggu hingga aplikasi selesai dijalankan.

## 📌 Catatan

- Aplikasi menggunakan SQLite untuk menyimpan data secara lokal.
- Koneksi internet tidak diperlukan untuk menjalankan fitur utama aplikasi setelah aplikasi tersedia di perangkat.
- File `.npmrc` menggunakan konfigurasi `legacy-peer-deps=true` untuk membantu mengatasi konflik dependensi saat instalasi.

## 🎯 Tujuan Aplikasi

Aplikasi ini dibuat untuk mempermudah proses pencatatan dan pemantauan kondisi lapangan secara digital, sehingga data laporan dapat dikelola dengan lebih praktis, terstruktur, dan efisien.

---

**Dibuat menggunakan React Native, Expo, TypeScript, dan SQLite.**

![Banner TailAdmin, template dasar antarmuka](./banner.png)

# <img src="./public/images/logo/logo-icon.svg" alt="Logo RT Management" width="28" /> RT Management - Frontend

Aplikasi web satu halaman (SPA) untuk pengurus RT dalam mengelola data warga, rumah, iuran, dan kas. Dibangun dengan React, TypeScript, dan Tailwind CSS, serta terhubung ke REST API Laravel di [rtmanagementbackend](https://github.com/crashbug01/rtmanagementbackend).

Tampilan dasarnya menggunakan template open source [TailAdmin React](https://github.com/TailAdmin/free-react-tailwind-admin-dashboard) (banner di atas berasal dari template tersebut). Halaman dan alur pengelolaan RT, integrasi API, serta autentikasi dikembangkan di atasnya.

## Fitur

### Dashboard

- Grafik pemasukan, pengeluaran, dan saldo kas per bulan.
- Total saldo tahunan dengan pilihan tahun.

### Warga

- Daftar dan pendaftaran warga, termasuk unggah foto KTP.
- Perubahan data dan penggantian foto KTP.

### Rumah

- Daftar rumah beserta status hunian dan penghuni saat ini.
- Penambahan rumah dan perubahan kode rumah.
- Penempatan penghuni, pengosongan rumah, dan riwayat penghuni.

### Pembayaran

- Pencatatan iuran kebersihan dan satpam, bulanan atau tahunan.
- Daftar pembayaran dengan status lunas atau belum, serta perubahan nominal.

### Pengeluaran

- Pencatatan, perubahan, dan penghapusan pengeluaran kas.

### Umum

- Login, logout, dan proteksi halaman.
- Mode terang dan gelap.
- Tata letak responsif dengan sidebar yang bisa diciutkan.

## Teknologi

| Bagian         | Teknologi                  |
| -------------- | -------------------------- |
| Library UI     | React 19                   |
| Bahasa         | TypeScript 5.7             |
| Build tool     | Vite 6                     |
| Styling        | Tailwind CSS 4             |
| Routing        | React Router 7             |
| HTTP client    | Axios                      |
| Grafik         | ApexCharts                 |
| Pemilih tanggal | Flatpickr                 |
| Linting        | ESLint 9                   |

## Keahlian yang Diterapkan

- Pengembangan antarmuka berbasis komponen dengan React Hooks.
- Pengetikan data dengan TypeScript.
- Integrasi REST API, termasuk interceptor Axios untuk token dan penanganan respons 401.
- Proteksi rute di sisi klien.
- Unggah berkas dengan `FormData`.
- Visualisasi data keuangan.
- Desain responsif dengan Tailwind CSS.
- Penyesuaian template admin menjadi aplikasi dengan kebutuhan yang spesifik.

## Instalasi

### Prasyarat

- Node.js 20 atau lebih baru beserta npm
- [Backend API](https://github.com/crashbug01/rtmanagementbackend) yang sudah berjalan

### Langkah

```bash
git clone https://github.com/crashbug01/rtmanagementfrontend.git
cd rtmanagementfrontend
npm install
npm run dev
```

Buka alamat yang muncul di terminal, biasanya `http://localhost:5173`.

### Alamat API

Secara bawaan aplikasi mengakses `http://localhost:8000/api`. Jika backend berjalan di alamat lain, ubah `baseURL` di `src/util/api.tsx`.

### Akun Demo

Tersedia setelah seeder backend dijalankan.

| Email                    | Password      |
| ------------------------ | ------------- |
| `admin@rtmanagement.com` | `password123` |

## Cara Penggunaan

1. Masuk menggunakan akun admin.
2. Tambahkan data warga melalui menu **Warga**.
3. Tambahkan rumah melalui menu **Rumah**, lalu gunakan tombol **Assign** untuk menempatkan penghuni.
4. Catat iuran melalui menu **Pembayaran**.
5. Catat biaya operasional melalui menu **Pengeluaran**.
6. Pantau arus kas di **Dashboard**.

Saat penghuni pindah, gunakan **Kosongkan** atau tempatkan penghuni baru. Data lama tetap bisa dilihat melalui tombol **Riwayat**.

## Perintah yang Tersedia

| Perintah          | Fungsi                                      |
| ----------------- | ------------------------------------------- |
| `npm run dev`     | Menjalankan server pengembangan             |
| `npm run build`   | Memeriksa tipe dan membuat build produksi   |
| `npm run preview` | Meninjau hasil build secara lokal           |
| `npm run lint`    | Memeriksa kualitas kode dengan ESLint       |

## Struktur Proyek

```text
src/
  components/   Komponen per fitur (resident, house, payment, expense, dashboard)
  context/      State tema dan sidebar
  layout/       Header, sidebar, dan kerangka halaman
  pages/        Halaman yang dipetakan ke rute
  util/         Konfigurasi Axios
  App.tsx       Definisi rute
```

## Lisensi

Template dasar TailAdmin menggunakan lisensi MIT. Lihat [LICENSE.md](./LICENSE.md).

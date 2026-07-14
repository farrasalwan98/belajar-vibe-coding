# Project Setup: Bun + ElysiaJS + Drizzle + MySQL

## Deskripsi
Proyek ini bertujuan untuk membangun service backend dengan performa tinggi menggunakan ekosistem terbaru. Runtime yang digunakan adalah Bun, framework web menggunakan ElysiaJS, dan pengelolaan database MySQL menggunakan Drizzle ORM.

Dokumen ini berisi panduan tingkat tinggi (*high-level*) untuk diimplementasikan.

## Langkah-langkah Implementasi (High Level)

### 1. Inisialisasi Proyek
- Lakukan inisialisasi proyek Bun baru di direktori ini.
- Siapkan kerangka dasar proyek (seperti file `package.json`, `tsconfig.json`, dsb).

### 2. Instalasi Dependensi Utama
- Tambahkan framework web: **ElysiaJS**.
- Tambahkan ORM dan database driver: **Drizzle ORM** beserta driver untuk **MySQL** (misalnya `mysql2`).

### 3. Konfigurasi Database (Drizzle & MySQL)
- Siapkan pengaturan koneksi ke database MySQL (gunakan variabel lingkungan / file `.env`).
- Buat setidaknya satu skema (*schema*) Drizzle sederhana (contoh: tabel `users` atau `items`) untuk memastikan ORM dapat berjalan.
- Siapkan mekanisme atau *script* untuk melakukan migrasi skema Drizzle ke dalam database MySQL.

### 4. Setup Server ElysiaJS
- Buat file *entry point* (misalnya `src/index.ts`).
- Konfigurasikan server Elysia agar berjalan di port tertentu.
- Buat endpoint dasar (contoh: `GET /` atau `GET /health`) yang merespon dengan status sukses untuk memastikan server berjalan dengan baik.

### 5. Integrasi Server & Database
- Gabungkan koneksi Drizzle agar dapat digunakan di dalam route Elysia.
- Buat satu contoh endpoint sederhana yang melakukan operasi baca/tulis ke database MySQL untuk memvalidasi bahwa integrasi telah berhasil.

## Kriteria Penerimaan (Acceptance Criteria)
- Proyek berhasil berjalan (misal dengan `bun run dev` atau perintah setara) tanpa error.
- Server dapat menerima request dari client (via browser / curl / Postman).
- Server berhasil melakukan query ke database MySQL secara langsung menggunakan Drizzle.

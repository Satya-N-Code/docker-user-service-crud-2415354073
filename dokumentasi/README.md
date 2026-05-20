# Laporan Hasil Praktikum: Final Project Aplikasi Berbasis Container

## Identitas Mahasiswa

- **Nama:** Satya Narendra Udayana
- **NIM:** 2415354073
- **Kelas/Rombel:** TRPL 4A
- **Tanggal Praktikum:** 20 Mei 2026

---

## Teknologi & Tools yang Digunakan

- **Sistem Operasi:** Windows 11 (& Linux sebagai os bantuan untuk Docker Desktop)
- **Containerization:** Docker & Docker Hub
- **Bahasa Pemrograman / Framework:** Node.js
- **Tools Lain:** VS Code, Git, Ekstensi ThunderClient

---

## Langkah-Langkah Praktikum & Dokumentasi

### Langkah 1: [Menyusun Struktur Folder]

Pada Langkah pertama, saya menyusun struktur folder terlebih dahulu, agar nantinya lebih mudah mengkonfigurasi setiap file,

**Dokumentasi/Screenshot:**
![Gambar Susunan Awal Struktur Folder](img/langkah1.png)

---

### Langkah 2: [Menginstall Dependencies Node.js]

Untuk membangun REST API dan menghubungkannya dengan database MySQL, kita membutuhkan beberap library dasar, terutama dotenv untuk membaca file .env ke dalam aplikasi.

```bash
npm install express mysql2 dotenv
```

**Dokumentasi/Screenshot:**
![Proses install Berhasil](img/langkah2.png)

---

### Langkah 3: [Pembuatan Dockerfile]

Setelah selesai melakukan instalasi dependensi, selanjutnya menyusun Dockerfile, khususnya Dockerfile yang sudah di Optimizes (menggunakan alpine dan lainnya.)

**Dokumentasi/Screenshot:**
![Gambar Susunan Dockerfile](img/langkah3.png)

---

### Langkah 4: [Melakukan Running docker compose up]

Setelah tahap pembuatan Dockerfile, saya juga sudah ,melakukan pembuatan pada app.js, .dockerignore, dan file .env, pada dokumentasi kali ini akan langsung mengarah pada docker compose up, jadi pada tahap ini saya melakukan run docker compose up pada root project. Proses build serta container juga sudah berjalan, saya sudah mencoba membuka http://localhost:8080 dan berhasil, dan Container phpmyadmin-app2 terlihat sudah berjalan normal.

**Dokumentasi/Screenshot:**
![Run docker compose up Berhasil, serta Phpmyadmin juga sudah tampil](img/langkah4.png)

### Langkah 4: [Mencoba keempat Endpoint, menggunakan ekstensi ThunderClient]

Pada langkah 4, adalah proses percobaan Get, Post, Put, dan Delete, apakah semuanya berfungsi atau tidak.

**Dokumentasi/Screenshot:**
![Mencoba Endpoint Get Behasil!](img/endpointget.png)
![Mencoba Endpoint Post Behasil!](img/endpointpost.png)
![Mencoba Endpoint Put Behasil!](img/endpointput.png)
![Mencoba Endpoint Delete Behasil!](img/endpointdelete.png)
## Kesimpulan

Tuliskan kesimpulan singkat atau kendala yang Anda hadapi beserta solusinya selama melakukan praktikum ini di sini.

Kesimpulan:
Berdasarkan hasil praktikum yang telah dilakukan, proses pembangunan aplikasi berbasis container menggunakan Docker berhasil dijalankan dengan baik. Seluruh tahapan mulai dari penyusunan struktur project, instalasi dependencies Node.js, pembuatan Dockerfile, konfigurasi Docker Compose, hingga pengujian endpoint REST API menggunakan ThunderClient dapat berjalan sesuai harapan. Selain itu, integrasi aplikasi dengan database MySQL serta phpMyAdmin juga berhasil dilakukan tanpa kendala yang signifikan. Praktikum ini memberikan pemahaman lebih mendalam mengenai konsep containerization, manajemen service menggunakan Docker Compose, serta implementasi REST API berbasis Node.js dalam lingkungan yang terisolasi dan terstruktur.

kendala paling umum yang terjadi selama saya melakukan praktikum adalah, kesalahan penggunaan command, dan terkadang sering lupa untuk build ulang setelah mengganti hardcode.
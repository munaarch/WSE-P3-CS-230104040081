# Praktikum Web Service Engineering - Week 3: Web Service Architecture

Repository ini berisi source code hasil praktikum **Modul 3** mata kuliah Web Service Engineering. Fokus utama praktikum ini adalah mempelajari, mengimplementasikan, dan membandingkan tiga model arsitektur utama dalam pengembangan Web Service: **Client-Server (Monolithic)**, **Service-Oriented Architecture (SOA)**, dan **Microservices**.

## 👤 Identitas Mahasiswa

| Informasi | Detail |
| :--- | :--- |
| **Nama** | **Muna Rahimatul 'Olya** |
| **NIM** | **230104040081** |
| **Kelas** | **TI 23 B** |
| **Mata Kuliah** | **Web Service Engineering** |

---

## 📚 Topik Pembelajaran
Berdasarkan Laporan Praktikum Modul 3, materi yang diimplementasikan mencakup tiga skenario arsitektur:

1.  **Client-Server (Monolithic)**:
    * Membangun server tunggal sederhana.
    * Semua logika (Autentikasi, Data, Logic) berada dalam satu aplikasi.
2.  **Service-Oriented Architecture (SOA)**:
    * Memisahkan sistem menjadi layanan-layanan besar yang terintegrasi (Auth Service & Data Service).
    * Menggunakan token untuk keamanan komunikasi antar layanan.
3.  **Microservices**:
    * Memecah sistem menjadi layanan-layanan kecil independen (*Auth, Product, Order, Notification*) yang diakses melalui **API Gateway**.

---

## 🚀 Implementasi Arsitektur

* **Client-Server**: Server tunggal berjalan di Port 3000.
* **SOA**: Terdiri dari Auth Service (Port 4000) dan Data Service (Port 5000).
* **Microservices**: Menggunakan API Gateway sebagai pintu masuk ke berbagai service (Auth, Product, Order, Notification).

---

## 🛠️ Tools & Lingkungan Kerja
* **Language**: JavaScript (Node.js)
* **Framework**: Express.js
* **Dependencies**: `express`, `body-parser`, `axios`.
* **Tools**: VS Code, Postman.

---

## 💻 Cara Menjalankan Project

Berikut adalah panduan lengkap untuk menjalankan ketiga skenario arsitektur. Pastikan Anda sudah menginstall dependencies dengan `npm install` di setiap folder project.

```bash
# --- 1. MENJALANKAN CLIENT-SERVER (MONOLITHIC) ---
# Masuk ke folder client-server
cd client-server
node server.js
# > Server berjalan di http://localhost:3000


# --- 2. MENJALANKAN SOA (Buka 2 Terminal Berbeda) ---
# Terminal A: Jalankan Auth Service
cd soa/auth-service
node server.js
# > Auth Service running on port 4000

# Terminal B: Jalankan Data Service
cd soa/data-service
node server.js
# > Data Service running on port 5000


# --- 3. MENJALANKAN MICROSERVICES (Buka Terminal untuk Gateway & Services) ---
# Terminal 1: API Gateway (Pintu Masuk Utama)
node gateway.js

# Terminal 2: Auth Service
node auth-service.js

# Terminal 3: Product Service
node product-service.js

# (Opsional) Terminal 4 & 5 untuk Order & Notification Service jika diperlukan

Dibuat untuk memenuhi tugas Praktikum Web Service Engineering - Arsitektur Web Service.
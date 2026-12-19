# 🏠 KosHub-App

**Sistem Informasi Pencarian, Booking, dan Pembayaran Kamar Kos**  
*Tugas Besar Analisis dan Perancangan Perangkat Lunak (APLA) — Kelompok 4*

---

## 👥 Identitas Kelompok

| No | Nama Lengkap | NIM |
| :--- | :--- | :--- |
| 1 | Muhammad Zulfahmi | 24343065 |
| 2 | Nadia Rahma Putri | 24343067 |
| 3 | Syariqithi Aulya | 24343069 |
| 4 | Putri Namora | 24343019 |
| 5 | Hasan Muhamad Yasin | 24343010 |

---

## 📌 Latar Belakang & Fungsi Sistem

Pencarian tempat kos serta proses pemesanan dan pencatatan pembayaran secara manual sering kali menyulitkan calon penghuni dalam membandingkan ketersediaan kamar, sekaligus merepotkan pengelola kos dalam memverifikasi transaksi.

**KosHub** hadir sebagai platform berbasis aplikasi yang menghubungkan calon penghuni dengan pengelola kos dalam satu alur terintegrasi:
`Lihat Kamar` ➔ `Ajukan Booking` ➔ `Persetujuan Pengelola` ➔ `Bayar & Unggah Bukti` ➔ `Verifikasi` ➔ `Kelola Data Penghuni`

### ✨ Fitur Utama
* **Katalog & Pencarian Kamar:** Menampilkan daftar kamar kos beserta harga, fasilitas, dan status ketersediaan.
* **Booking dengan Persetujuan Pengelola:** Calon penghuni dapat mengajukan pemesanan kamar yang langsung diteruskan untuk dikonfirmasi pengelola.
* **Unggah & Verifikasi Bukti Pembayaran:** Memudahkan penghuni mengirim bukti transfer dan pengelola memvalidasi pembayaran.
* **Notifikasi Otomatis:** Memberikan pembaruan status pengajuan *booking* dan verifikasi pembayaran.
* **Pengelolaan Data Kamar & Penghuni:** Dasbor bagi pengelola untuk mengatur ketersediaan unit dan daftar penghuni aktif.

---

## 🎨 Prototipe Aplikasi (Figma)

Prototipe antarmuka interaktif **KosHub** dirancang menggunakan **Figma** dan dapat diakses melalui tautan berikut:

* 🔗 **Tautan Prototipe Figma:** [https://www.figma.com/proto/EbUnKO8LWXClJepYoOvoXB/Tugas-10---Prototype-KosHub?node-id=1-2&t=kTRsJaluj6wkYqR2-1]


### 🚀 Langkah Membuka & Menjalankan Versi yang Dinilai:
1. Klik tautan prototipe Figma di atas melalui peramban (*browser*).
2. Jika halaman terbuka dalam mode *Design* (kanvas), klik tombol **Present** (ikon segitiga **▶** di pojok kanan atas) untuk masuk ke tampilan prototipe interaktif.
3. Pada panel sebelah kiri layar *Present*, pilih **Flow** sesuai peran pengguna yang ingin diuji:
   * **Flow 1 — Calon Penghuni Kos:** Mulai dari halaman *Splash/Login* ➔ pencarian kamar ➔ detail kamar ➔ pengajuan *booking* ➔ unggah bukti pembayaran.
   * **Flow 2 — Pengelola Kos:** Mulai dari *Login Pengelola* ➔ dasbor kelola kamar ➔ konfirmasi pesanan masuk ➔ verifikasi bukti pembayaran.
4. Klik elemen tombol pada layar ponsel simulasi untuk berpindah antarhalaman sesuai alur sistem.

---

## 📁 Struktur Repositori

Seluruh artefak perancangan dari tahap UTS hingga versi final UAS tersusun dalam direktori berikut:

* **`Diagram/`** *(Format PNG / SVG)*
  * **Artefak UTS:** BPMN (*as-is* & *to-be*), User Persona, Use Case Diagram, Activity Diagram, dan Class Diagram.
  * **Artefak Pasca-UTS:** C4 Model (*System Context*, *Container*, dan *Component Diagram*), Diagram Arsitektur Sistem, Sequence Diagram, dan ERD (*Entity Relationship Diagram*).
* **`Dokumen/`** *(Format PDF / Markdown)*
  * *Software Requirements Specification* (SRS) versi final.
  * *Use Case Specification* versi final.
  * *Requirements Traceability Matrix* (RTM) versi final.
  * Salinan PDF Laporan Final (mencakup hasil UTS dan pekerjaan setelah UTS).

---

## 🛠️ Metode Pengembangan
Sistem ini dirancang menggunakan pendekatan **Agile (Scrum)** secara iteratif dan inkremental.

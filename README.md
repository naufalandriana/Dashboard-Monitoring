# 📡 Dashboard Monitoring Backup SQL ke NAS

## 📝 Deskripsi Proyek

Proyek ini merupakan **dashboard monitoring jaringan dan backup database SQL** berbasis **PHP** yang digunakan untuk memastikan proses **backup database dari server ke NAS berjalan dengan baik dan selalu up-to-date**.

Sistem dirancang untuk memantau:

* Proses backup database SQL dari **server utama** ke **NAS**
* Ketersediaan file backup terbaru
* Kegagalan backup yang terjadi

Jika terjadi kegagalan backup atau backup tidak masuk sesuai jadwal, sistem akan **mendeteksi dan menampilkan status peringatan** pada dashboard.

---

## 🖧 Topologi Sistem

Secara sederhana, topologi sistem berjalan sebagai berikut:

```
[ Server ]
    │
    │ 1. Proses database SQL
    │
    │ 2. Backup database (SQL dump)
    │
    ▼
[ NAS ]
    │
    │ 3. Penyimpanan backup
    │
    ▼
[ Dashboard Monitoring (PHP) ]
```

### Penjelasan Topologi:

1. **Server** menjalankan database SQL (MySQL/MariaDB).
2. Database dibackup secara otomatis setiap beberapa jam dalam bentuk file `.sql`.
3. File backup dikirim ke **NAS** melalui **FTP**.
4. Dashboard monitoring akan:

   * Mengecek apakah file backup terbaru sudah masuk ke NAS
   * Membandingkan waktu backup terakhir
   * Menampilkan status *Backup OK* atau *Backup Gagal*

---

## ⚙️ Fitur Utama

* ✅ Monitoring backup database SQL
* ⏱️ Pengecekan backup berkala (harian / per jam)
* 🚨 Deteksi kegagalan backup otomatis
* 📊 Tampilan dashboard status backup
* 🔐 Monitoring berbasis server internal
* 📁 Validasi file backup di NAS

---

## 🛠️ Teknologi yang Digunakan

* **PHP** – Backend dan dashboard monitoring
* **MySQL / MariaDB** – Database utama
* **FTP** – Media transfer backup ke NAS
* **NAS** – Media penyimpanan backup
* **Linux Server** – Environment server

---

## 🔄 Alur Kerja Sistem

1. Server melakukan dump database SQL secara otomatis.
2. File hasil backup dikirim ke NAS via FTP.
3. Dashboard monitoring melakukan pengecekan:

   * Apakah file backup ada
   * Apakah timestamp sesuai jadwal
4. Jika backup gagal atau file tidak ditemukan:

   * Status ditandai **GAGAL**
   * Sistem menampilkan peringatan di dashboard

---

## 🎯 Tujuan Sistem

* Memastikan **keamanan dan ketersediaan data**
* Meminimalkan risiko kehilangan database
* Memberikan **monitoring real-time** terhadap backup
* Membantu administrator dalam pengawasan server dan NAS

---

## 👤 Author

**Aland**
IT Infrastructure / Network Engineer Intern

---

## 📌 Catatan

Proyek ini dikembangkan untuk kebutuhan monitoring internal dan dapat dikembangkan lebih lanjut dengan:

* Notifikasi Email / Telegram
* Grafik histori backup
* Multi-server monitoring

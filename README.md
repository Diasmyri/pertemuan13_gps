# pertemuan13_gps

Aplikasi mobile untuk mata kuliah Aplikasi Mobile. Isinya login Firebase, notifikasi, chat, dan pelacak lari GPS.

## Fitur

- Login dan daftar akun pakai Firebase
- Profil mahasiswa (nama, NIM, prodi, angkatan, nomor HP)
- Notifikasi dari admin, masuk ke HP dan kotak masuk aplikasi
- Chat 1 lawan 1 seperti WhatsApp, ada status online dan tanda dibaca
- Pelacak lari GPS: peta rute, jarak, waktu, dan pace
- Riwayat lari tiap pengguna, tersimpan di server
- Web admin buat kirim notifikasi dan lihat riwayat lari semua pengguna

## Dibangun bertahap

| Materi | Topik |
|---|---|
| P8 | Login Firebase |
| P9 | Push notification (FCM) |
| P10 | Backend Flask + MySQL |
| P11 | Flutter terhubung ke backend |
| P12 | Fitur chat |
| P13 | Pelacak lari GPS |

## Teknologi

- Flutter dan Dart buat aplikasi HP
- Firebase buat login dan push notification
- Python Flask buat backend
- MySQL buat database
- OpenStreetMap buat peta, tanpa API key
- ngrok biar HP bisa akses backend di laptop

## Cara menjalankan

1. Nyalakan MySQL dari Laragon.
2. Import database: `schema.sql`, `schema_chat.sql`, lalu `schema_lari.sql` di folder `notification_api`.
3. Siapkan file `notification_api/.env` dan `notification_api/service-account.json` (file rahasia, tidak ikut ke GitHub).
4. Jalankan backend:

   ```powershell
   cd notification_api
   python app.py
   ```

5. Di terminal lain, jalankan ngrok:

   ```powershell
   ngrok http 5000
   ```

6. Colok HP (USB debugging aktif), lalu jalankan aplikasi pakai URL ngrok yang lagi tampil:

   ```powershell
   cd login_firebase
   flutter run --dart-define=API_BASE_URL=https://URL-NGROK-KAMU/api
   ```

Sesudah aplikasi kebuka di HP, kabel boleh dilepas. Backend dan ngrok tetap harus jalan biar data bisa tersimpan. URL ngrok gratis ganti tiap ngrok dinyalakan ulang, jadi selalu pakai URL yang lagi tampil.

## Cara kerja singkat

Pengguna login lewat Firebase, aplikasi dapat token, token dikirim ke backend buat verifikasi. Data profil, chat, notifikasi, dan riwayat lari diambil dari backend Flask dan disimpan di MySQL. Pas lari, GPS HP merekam rute; sesudah Finish dan Simpan, hasilnya masuk database atas nama pengguna yang login.

## Struktur folder

```text
login_firebase/     Aplikasi Flutter
notification_api/   Backend Flask + file SQL database
docs/screenshots/   Gambar hasil pengujian
```

## Hasil pengujian

| Pengujian | Hasil |
|---|---|
| Unit test pelacak lari | Berhasil - 13 test lulus |
| Import schema lari ke database | Berhasil - Tabel jadi 9, ada `runs` dan `run_points` |
| Backend + ngrok | Berhasil - Jalan, HP bisa akses |
| Aplikasi di HP fisik | Berhasil - Terpasang dan terbuka |
| Simpan hasil lari | Berhasil - Data masuk database |

## Screenshot Pengujian

| Login Firebase | Dashboard |
|---|---|
| ![Login Firebase](docs/screenshots/01-login.jpeg) | ![Dashboard](docs/screenshots/02-dashboard.jpeg) |

| Pelacak lari GPS | Riwayat lari |
|---|---|
| ![Pelacak lari GPS](docs/screenshots/03-siap-lari.jpeg) | ![Riwayat lari](docs/screenshots/04-riwayat-lari.jpeg) |

Data hasil lari di tabel `runs` database `kampus_notif`:

![Tabel runs di phpMyAdmin](docs/screenshots/05-database-runs.png)

## Video Pengujian

Video pengujian pelacak lari GPS dari Dashboard, Riwayat, Start lari, Finish, Simpan, sampai hasil lari masuk Riwayat:

[Tonton video pengujian](docs/videos/video-pengujian.mp4)

## Catatan

- Jangan commit `.env` dan `service-account.json`, itu file rahasia.
- Data lari baru masuk database sesudah Finish lalu Simpan, dan harus login dulu.

## Pembuat

Dias Mayri â€” NIM 1124160056 â€” Kelas TI24PSE3 â€” Mata Kuliah Aplikasi Mobile


# Daftar dan Masuk

## Mendaftar akun

Buka halaman **Daftar** (`/register`), atau klik **Daftar** di halaman depan.

> 🎬 Mau lihat prosesnya langsung? Tonton [Tutorial: Daftar sebagai Guru](Tutorial-Daftar-Guru).

![Halaman Daftar untuk guru](images/daftar-guru.png)

1. Pilih peran: **Siswa** (belajar & latihan) atau **Guru** (mengelola kelas).
2. Isi **nama lengkap**, **email**, dan **password** (minimal 8 karakter), lalu ulangi password.
3. Khusus guru:
   - Isi **nama sekolah**, misalnya "SMP Negeri 1 Surabaya".
   - Kalau server memakai **kode pendaftaran guru**, isi kodenya. Kode ini didapat dari pengelola aplikasi.
4. Centang persetujuan **Syarat dan Ketentuan** serta **Kebijakan Privasi**.
5. Klik **Buat akun**.

Siswa langsung bisa memakai aplikasi. Guru harus menunggu persetujuan Super Admin (lihat [Status akun guru](#status-akun-guru)).

> Pendaftaran guru bisa **ditutup** oleh Super Admin, atau **penuh** kalau jumlah guru sudah mencapai batas. Siswa tetap bisa mendaftar seperti biasa.

### Daftar dengan Google (khusus guru)

Kalau tombol **Lanjut dengan Google** (halaman Masuk) atau **Daftar sebagai guru dengan Google** (halaman Daftar) tampil, guru bisa mendaftar memakai akun Google tanpa membuat password.

- Akun Google **selalu** menjadi akun guru yang menunggu persetujuan.
- Setelah masuk, guru diminta mengisi **nama sekolah** dulu. Halaman guru tidak bisa dibuka sebelum nama sekolah diisi, walaupun akunnya sudah disetujui.
- Siswa **tidak bisa** memakai Google. Siswa mendaftar dengan email atau dibuatkan akun oleh guru.

![Halaman isi nama sekolah setelah daftar dengan Google](images/isi-sekolah.png)

## Masuk (login)

Buka halaman **Masuk** (`/login`):

- Kolom pertama bisa diisi **email** atau **username**. Username dipakai oleh siswa yang akunnya dibuatkan guru.
- Isi password, lalu klik **Masuk**.
- Guru masuk ke **Dashboard Guru**, siswa masuk ke **Beranda Siswa**.

Untuk keluar, klik **Keluar** di menu samping (komputer) atau lewat tombol **Menu** (HP).

## Lupa password

**Akun dengan email:**

1. Di halaman Masuk, klik **Lupa kata sandi?**
2. Masukkan email akun, lalu kirim.
3. Buka email dari Harmoni dan klik tautan reset. Tautan hanya berlaku sebentar.
4. Buat password baru, lalu masuk lagi.

Kalau email tidak datang, cek folder Spam. Kalau tetap tidak ada, mungkin server belum memasang pengiriman email (SMTP). Hubungi pengelola aplikasi.

**Akun dengan username (dibuatkan guru):** tidak ada email di balik akun ini, jadi minta **guru** mereset password dari halaman kelas. Password baru hanya ditampilkan sekali kepada guru.

## Status akun guru

Setelah mendaftar, guru melihat halaman status akun sampai akunnya bisa dipakai:

![Halaman status akun: menunggu persetujuan](images/status-akun.png)

| Status | Arti | Yang perlu dilakukan |
|---|---|---|
| **Isi nama sekolah** | Nama sekolah belum diisi (biasanya setelah daftar dengan Google) | Isi nama sekolah di halaman itu |
| **Menunggu persetujuan** | Akun sudah dibuat, tapi belum disetujui | Tunggu, lalu cek lagi nanti |
| **Dinonaktifkan** | Akun diblokir sementara oleh Super Admin | Hubungi pengelola aplikasi |
| **Aktif** | Akun bisa dipakai | Langsung masuk ke Dashboard Guru |

## Mengubah profil dan password

Buka menu **Profil**. Di sini kamu bisa mengubah nama, nama sekolah (guru), dan password.

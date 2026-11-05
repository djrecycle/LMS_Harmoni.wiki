# Tanya Jawab (FAQ)

## Akun dan login

**Saya guru, sudah daftar, tapi tidak bisa masuk ke dashboard.**
Akun guru harus disetujui Super Admin dulu. Selama menunggu, yang tampil adalah halaman status akun. Lihat [Status akun guru](Daftar-dan-Masuk#status-akun-guru).

**Tidak ada pilihan untuk daftar sebagai guru, atau muncul pesan pendaftaran ditutup/penuh.**
Super Admin menutup pendaftaran guru atau jumlah guru sudah mencapai batas. Hubungi pengelola aplikasi.

**Siswa tidak menemukan cara mendaftar.**
Memang begitu. Siswa tidak bisa mendaftar sendiri. Akun siswa dibuat oleh guru, lalu guru memberikan username dan password. Lihat [Akun siswa](Daftar-dan-Masuk#akun-siswa).

**Siswa tidak bisa login dengan Google.**
Memang begitu. Login Google hanya untuk guru. Siswa memakai username (atau email, untuk akun lama) + password.

**Email reset password tidak datang.**
Cek folder Spam. Kalau tetap tidak ada, server mungkin belum memasang SMTP (pengiriman email), sehingga tautan reset hanya tercatat di log server. Siswa dengan akun username harus minta guru mereset password.

**Siswa lupa username.**
Guru bisa melihat username siswa di halaman kelas.

## Audio, mikrofon, dan MIDI

**Tombol rekam atau mikrofon tidak berfungsi.**
- Aplikasi harus dibuka lewat **HTTPS** (alamat diawali `https://`). Ini aturan browser, bukan pengaturan aplikasi.
- Izinkan akses mikrofon saat browser bertanya. Kalau terlanjur ditolak, klik ikon gembok di samping alamat situs, lalu izinkan Mikrofon.

**Keyboard MIDI tidak terdeteksi.**
- Pakai **Chrome, Edge, atau Opera** di komputer atau Android. Safari dan semua browser di iPhone/iPad tidak mendukung MIDI.
- Colok keyboard **sebelum** membuka halaman piano, atau muat ulang halaman setelah mencolok.
- Izinkan akses MIDI saat browser bertanya.

**Suara tidak keluar di HP.**
Matikan mode senyap/getar, naikkan volume media, lalu ketuk sekali tombol putar. Browser HP baru mengizinkan suara setelah layar disentuh.

## AI

**Muncul pesan "Fitur AI belum aktif".**
Masukkan API key di menu **Pengaturan AI**, lalu klik **Tes koneksi**. Lihat [Pengaturan AI](AI-dan-Administrasi#pengaturan-ai).

**AI berhenti dengan pesan batas harian.**
Setiap guru punya batas pemakaian AI per hari. Coba lagi besok. Kalau kuota gratis Gemini habis, pesan errornya akan menjelaskan alasannya.

**Perangkat Ajar lama sekali.**
Satu dokumen butuh 1–3 menit dan dikerjakan di latar belakang. Halaman boleh ditinggal. Kalau lebih dari 20 menit masih "diproses", dokumen ditandai gagal dan jatah AI dikembalikan.

## Upload dan penyimpanan

**Muncul pesan "Ruang upload penuh".**
Hapus file yang tidak terpakai (materi atau materi latihan lama), atau minta tambahan ruang ke Super Admin. Video sebaiknya diunggah ke YouTube, lalu tautannya ditempel di materi.

## Nilai

**Nilai kuis siswa belum muncul.**
Kuis yang berisi soal isian tanpa kunci jawaban menunggu dinilai manual oleh guru.

**Siswa mengerjakan kuis dua kali, nilai mana yang dipakai?**
Nilai terbaik.

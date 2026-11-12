# Tutorial Guru

Rekaman layar untuk guru yang ingin memakai Harmoni di **[musicclass.tech](https://musicclass.tech)**: cara mendaftar, lalu cara memakai fitur-fitur guru. Tutorial untuk siswa menyusul.

> Rekaman diputar sedikit lebih cepat dari aslinya. Nama, sekolah, dan email di rekaman hanyalah contoh.

## Bagian 1: Mendaftar dan mulai

### Mendaftar sebagai guru

Buka **musicclass.tech**, klik **Daftar sebagai guru**, lalu isi nama lengkap, **nama sekolah** (wajib), email, dan password. Centang persetujuan Syarat dan Ketentuan, lalu klik **Buat akun**.

Pendaftaran hanya untuk guru. Akun siswa nanti Anda buat sendiri dari aplikasi.

![Mendaftar sebagai guru](images/guru-1-daftar.gif)

### Menunggu persetujuan, lalu masuk

Akun baru **menunggu persetujuan admin**. Admin memeriksa nama, email, dan sekolah Anda. Setelah disetujui, masuk dengan email dan password Anda. Anda akan sampai di **Dashboard Guru**.

Supaya fitur AI bisa dipakai, buka **Pengaturan AI** dan tempel **API key** milik Anda sendiri. Key **Gemini** bisa dibuat gratis di [aistudio.google.com/apikey](https://aistudio.google.com/apikey). Klik **Simpan**, lalu **Tes koneksi**.

![Masuk dan mengatur AI](images/guru-2-masuk-dan-ai.gif)

## Bagian 2: Fitur guru dan cara memakainya

### 1. Kelas & Siswa

**Kelas & Siswa → Kelas baru** → isi nama kelas → **Buat kelas**. Kode undangan dibuat otomatis.

Siswa tidak mendaftar sendiri. Buatkan akunnya dengan **Tambah siswa manual**: isi nama, username terisi otomatis, dan password boleh dikosongkan. **Catat username dan password**, lalu berikan ke siswa, karena password hanya tampil sekali. Untuk banyak siswa sekaligus, pakai **Upload kelas & siswa** dari file Excel.

![Membuat kelas dan akun siswa](images/guru-3-kelas-siswa.gif)

### 2. Materi

**Materi → Materi baru** → isi judul dan topik → susun isi dari **blok** (heading, paragraf, daftar, tabel, klip audio, video, piano) → cek dengan **Pratinjau** → centang kelas dan atur **tanggal tayang** → **Simpan materi**. Materi muncul di "Materi Hari Ini" siswa pada tanggal itu. Isi materi juga bisa dibuat dengan **Buat isi dengan AI**.

![Membuat materi](images/guru-4-materi.gif)

### 3. Bank Soal

**Bank Soal → Soal baru** → pilih jenis soal. Ada 9 jenis: Pilihan Ganda, Pilihan Ganda Kompleks, Menjodohkan, Isian, Uraian/Essai, Benar/Salah, Soal Suara, Soal Video, dan MIDI Piano (dijawab dengan tuts piano). (Video di bawah direkam sebelum PG Kompleks, Menjodohkan, dan Uraian ditambahkan.) Tulis soal, isi pilihan, tandai **jawaban yang benar**, isi **TP / Topik**, lalu **Simpan ke bank soal**. Soal bisa dipakai ulang di banyak kuis.

![Membuat soal di bank soal](images/guru-5-bank-soal.gif)

### 4. Kuis

**Kuis → Kuis baru** → isi judul → pilih kelas → atur durasi, jadwal buka/tutup, dan jumlah percobaan → **Tambah** soal dari bank soal → **Simpan & terbitkan**. Kuis langsung muncul di halaman siswa. Dari halaman kuis, Anda bisa melihat siapa yang sudah mengerjakan, jawaban, dan rekaman siswa.

![Membuat kuis](images/guru-6-kuis.gif)

### 5. Nilai & Rapor dan menu lainnya

**Nilai & Rapor** dihitung otomatis dari kuis. Nilai satu kuis = **percobaan terbaik** siswa. Rekap bisa diunduh sebagai **CSV** atau dicetak sebagai PDF.

Menu lain yang bisa dipakai:

| Menu | Untuk apa |
|---|---|
| **Materi Latihan** | Lagu, lembar latihan, audio, atau video contoh untuk latihan siswa |
| **Lagu Piano** | Lagu "not jatuh" untuk Piano Virtual siswa, ditulis di piano roll atau dibuat AI |
| **Ujian** | Pilih CP/TP dan bobot soal, AI membuat kisi-kisi dan soal (bisa bergambar not balok/not angka), unduh file upload CBT atau jalankan online. Lihat [Ujian](Ujian) |
| **Generator AI** | Draf soal dan materi dari AI, diperiksa dulu sebelum disimpan |
| **Perangkat Ajar** | CP–TP–ATP, Modul Ajar, dan LKPD dari AI, siap diunduh sebagai Word |
| **Jadwal Guru** | Jadwal mengajar mingguan; saat jam pelajaran muncul tombol **Mulai Live Class** |
| **Jurnal Guru** | Catatan setiap pertemuan beserta presensi siswa |
| **Kalender Pendidikan** | Unggah kalender sekolah, AI merapikannya jadi kalender per bulan |

![Nilai & Rapor dan menu lainnya](images/guru-7-nilai-dan-menu-lain.gif)

Penjelasan lengkap setiap fitur ada di [Panduan Guru](Panduan-Guru) dan [AI dan Administrasi](AI-dan-Administrasi).

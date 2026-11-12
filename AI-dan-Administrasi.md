# AI dan Administrasi Guru

Fitur AI hanya untuk guru. Semua fitur lain tetap bisa dipakai tanpa AI.

## Pengaturan AI

Sebelum memakai AI, setiap guru memasukkan **API key miliknya sendiri** di menu **Pengaturan AI**. Biaya pemakaian AI ditagihkan ke akun guru di penyedia tersebut.

![Halaman Pengaturan AI untuk guru](images/pengaturan-ai-guru.png)

| Penyedia | Cara mendapat key | Catatan |
|---|---|---|
| **Gemini** (Google) | Buat di [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | Ada **kuota gratis**, cocok untuk mulai |
| **Anthropic** (Claude) | Buat di [console.anthropic.com](https://console.anthropic.com) | Berbayar |

Langkah:

1. Buka **Pengaturan AI**.
2. Tempel API key di kolom penyedia yang dipilih, lalu simpan.
3. Klik **Tes koneksi** untuk memastikan key bekerja.
4. Pilih model kalau perlu. Pilihan bawaan otomatis memakai model yang cocok.

Key disimpan **terenkripsi** dan tidak pernah ditampilkan lagi, hanya 4 karakter terakhirnya. Ada **batas pemakaian AI per hari** untuk setiap guru. Kalau permintaan AI gagal, jatah hari itu dikembalikan.

> Super Admin bisa memakai AI yang terpasang di server (Claude Code atau Ollama) tanpa key pribadi.

## Ujian

Di menu **Ujian**, AI menyusun **kisi-kisi** dari TP yang dipilih, menulis **soal** untuk setiap baris kisi-kisi, dan memilah soal yang perlu **gambar not balok / not angka** lalu menuliskannya agar digambar aplikasi. Panduan lengkap ada di halaman [Ujian](Ujian).

## Generator AI

AI membuatkan **draf soal** dan **draf materi/ringkasan**. Hasilnya bisa diperiksa dan diubah dulu sebelum disimpan ke Bank Soal atau Materi. Hasil AI ditulis dalam bahasa tampilan yang sedang dipakai.

## Perangkat Ajar

AI menyusun dokumen mengajar secara berurutan, dan setiap hasil bisa diunduh sebagai file **Word (.docx)**:

1. **CP – TP – ATP**. Bisa juga mengunggah CP-TP-ATP milikmu sendiri (`.docx`, `.pdf`, `.txt`) untuk dirapikan.
2. **Modul Ajar** untuk satu TP / bab.
3. **Materi guru** dengan **LKPD** (10 pilihan ganda + 5 esai HOTS) dan kunci jawaban.
4. **Materi siswa** (LKPD tanpa kunci jawaban).

Satu dokumen butuh 1–3 menit dan dikerjakan di latar belakang, jadi halamannya boleh ditinggal. Soal pilihan ganda dari Modul Ajar atau LKPD bisa langsung **disimpan ke Bank Soal**.

**Template Modul Ajar:** di **Perangkat Ajar → Template**, kamu bisa memakai template bawaan atau membuat template dari Modul Ajar sekolahmu sendiri (unggah `.docx`). Bagian, urutan, penomoran, huruf, dan instruksi untuk AI bisa diatur.

## Jadwal Guru

Jadwal mengajar mingguan: hari, jam mulai dan selesai, mata pelajaran, dan kelas. Jadwal ini juga dipakai untuk menampilkan tombol **Mulai Live Class** saat jam pelajaran.

## Jurnal Guru

Satu catatan untuk setiap pertemuan kelas:

- Materi yang diajarkan, kegiatan, kendala, dan catatan.
- **Presensi** setiap siswa: Hadir, Sakit, Izin, atau Alpa, dengan keterangan.

Kalau kamu membuat catatan baru untuk kelas dan tanggal yang sudah ada catatannya, catatan lama yang dibuka (tidak dobel). Jurnal bisa diunduh.

## Kalender Pendidikan

Unggah **Kalender Pendidikan** resmi sekolah (`.docx`, `.pdf`, `.xlsx`, atau `.txt`). AI merapikannya menjadi semester, minggu efektif, dan daftar kegiatan (libur, efektif, ujian, PTS, PAS, dan lainnya), lalu menampilkannya sebagai kalender per bulan dan tabel.

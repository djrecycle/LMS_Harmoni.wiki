# Ujian

Menu **Ujian** dipakai untuk menyusun ujian sekolah (PSAT, PSAS, PTS, sumatif) dari awal sampai siap dipakai:

1. Pilih **CP/TP** yang diujikan, lalu atur **jumlah dan bobot** setiap bentuk soal.
2. AI menyusun **kisi-kisi**.
3. AI menulis **soal** untuk setiap baris kisi-kisi, termasuk **gambar not balok / not angka** bila soalnya membutuhkan. Soal juga bisa diambil dari kuis atau bank soal.
4. **Unduh** kisi-kisi dan file soal untuk aplikasi CBT sekolah, dan/atau **jalankan ujian online** di Harmoni.

Fitur AI di menu ini butuh API key di [Pengaturan AI](AI-dan-Administrasi#pengaturan-ai). Tanpa AI, kisi-kisi dan soal tetap bisa diisi sendiri.

## 1. Membuat ujian: identitas, TP, dan bobot

**Ujian → Ujian baru**, lalu isi tiga bagian:

| Bagian | Isi |
|---|---|
| **Identitas ujian** | Judul, jenis ujian (PSAT, PSAS, PTS, …), mata pelajaran, kelas, fase, semester, tahun ajaran, alokasi waktu, sekolah. Sebagian terisi otomatis dari Perangkat Ajar |
| **CP/TP yang diujikan** | Centang TP dari dokumen **CP–TP–ATP** di [Perangkat Ajar](AI-dan-Administrasi#perangkat-ajar) (bisa disaring per kelas, ada tombol **Centang semua**), atau ketik TP sendiri, satu per baris |
| **Komposisi jumlah & bobot soal** | Jumlah soal dan **bobot %** untuk Pilihan Ganda (4 atau 5 pilihan jawaban), Pilihan Ganda Kompleks, Menjodohkan, Isian Singkat, dan Uraian/Essai |

Bawaannya **PG 20 soal (50%)**, **PG Kompleks 4 soal (25%)**, **Menjodohkan 16 soal (25%)**, sedangkan Isian Singkat dan Uraian 0. Semua angka bisa diubah. **Total bobot** sebaiknya 100. Ujian baru bisa diterbitkan online kalau jumlah bobot bentuk soal yang berisi soal tepat 100.

![Komposisi jumlah dan bobot soal](images/ujian-komposisi.png)

Pengaturan ini bisa diubah kapan saja lewat tombol **Pengaturan, TP & bobot** di halaman ujian.

## 2. Kisi-kisi

Di tab **1. Kisi-kisi**, klik **Buat kisi-kisi**. Dalam beberapa menit AI menyebar soal ke TP yang dipilih dan mengisi setiap baris dengan:

- **Tujuan pembelajaran (TP)**
- **Materi** pokok yang diuji
- **Indikator soal**
- **Level kognitif** (C1–C6)

Jumlah baris per bentuk soal mengikuti komposisi. Untuk Menjodohkan, AI mencampur model **Benar/Salah**, **Ya/Tidak**, dan **menjodohkan pernyataan dengan jawaban**.

![Kisi-kisi ujian](images/ujian-kisi-kisi.png)

Semua isi tabel bisa disunting langsung (tersimpan otomatis). Gunakan **Tambah baris** atau ikon tempat sampah untuk menambah/menghapus baris. **Buat ulang kisi-kisi** mengganti semua baris; soal yang sudah ditulis tetap ada di Bank Soal.

Kotak **Catatan untuk AI** bisa diisi permintaan khusus, misalnya *"gunakan cerita kegiatan musik di sekolah"*. **Unduh kisi-kisi (.docx)** menghasilkan tabel kisi-kisi per bentuk soal (No, TP, Materi, Indikator, Level Kognitif, Bentuk Soal).

## 3. Soal

Di tab **2. Soal** ada tiga cara mengisi soal. Ketiganya bisa dicampur.

| Cara | Langkah |
|---|---|
| **Tulis soal dengan AI** | Klik **Tulis soal**. AI menulis satu soal untuk setiap baris kisi-kisi yang belum punya soal, sesuai indikator dan levelnya. Soal tersimpan di Bank Soal |
| **Ambil soal dari kuis** | Pilih kuis → **Ambil soal**. Setiap soal masuk ke baris kosong sesuai bentuknya; kalau bentuk itu sudah penuh, baris baru ditambahkan. Soal suara, video, MIDI, dan benar/salah dilewati |
| **Pilih dari bank soal** | Di baris mana pun, klik **Pilih dari bank soal**, cari soal, lalu **Pakai**. Hanya soal yang bentuknya cocok yang muncul |

Setiap soal tampil lengkap dengan kunci jawaban yang ditandai hijau. Tombol di bawah soal:

- **Ubah soal**: membuka soal di Bank Soal, lalu kembali ke ujian setelah disimpan.
- **Ganti dari bank soal** / **Keluarkan**: mengganti atau melepas soal dari baris itu (soalnya tetap di Bank Soal).
- **Tambah gambar sendiri** / **Hapus gambar**.

Kalau AI gagal di sebagian baris (misalnya koneksi terputus), muncul pesan kuning. Klik **Tulis soal** lagi untuk mengisi baris yang masih kosong.

### Soal bergambar (not balok dan not angka)

Saat menulis soal, centang **Sertakan gambar bila cocok** (aktif bawaan). AI hanya memberi gambar pada soal yang memang membutuhkannya, seperti membaca nilai not, nama nada pada garis paranada, tanda istirahat, tanda birama, atau notasi angka. Soal tentang konsep, fungsi alat musik, atau sikap tidak diberi gambar.

AI menulis notasinya sebagai teks, lalu halaman ujian **menggambarnya** menjadi gambar soal. Biarkan halaman tetap terbuka beberapa detik sampai pesan **"Menggambar notasi…"** selesai.

![Soal ujian bergambar not balok](images/ujian-soal-bergambar.png)

Untuk menunjuk not tertentu, gambar diberi **label huruf** (A, B, C, D) di bawah not dan pilihan jawaban merujuk huruf itu.

| Jenis gambar | Siapa yang membuat |
|---|---|
| **Not balok** (satu paranada, kunci G atau F, dengan birama, nada dasar, akor, not bertitik, tanda istirahat, label) | AI menulis, aplikasi menggambar |
| **Not angka** (titik oktaf, garis ketukan, nada naik/turun, tanda tahan, label) | AI menulis, aplikasi menggambar |
| **Gambar lain** (foto alat musik, sikap tubuh, dan sebagainya) | AI hanya memberi tanda **"Soal ini perlu gambar"** beserta deskripsinya. Guru mengunggah gambarnya sendiri |

Untuk soal yang sudah ada (misalnya diambil dari kuis), klik **Tambahkan gambar ke soal yang cocok**. AI memeriksa soal yang belum bergambar dan menambahkan gambar bila perlu, tanpa mengubah kunci jawabannya. Soal yang sudah pernah dijawab siswa tidak diubah.

Notasi juga bisa ditulis sendiri di **Bank Soal → Ubah soal → Atau gambar notasi musik sebagai gambar soal**. Pilih **Notasi balok** atau **Notasi angka**, tulis notasinya (ada tombol **Pakai contoh** dan pratinjau langsung), lalu klik **Jadikan gambar soal**. Contoh penulisan:

```
Not balok:  time=4/4 | C4/q D4/q E4/q F4/q | G4/h G4/h | A4/8 A4/8 G4/q R/q G4/q | C5/w ||
Not angka:  do=C time=4/4 | 1 2 3 4 | 5 . 5 . | 6_ 6_ 5 0 5 | 1' . . . ||
Label:      C4/h[A]   atau   1[A]
```

## 4. Unduh dan terbitkan

Tab **3. Unduh & terbitkan**:

![Unduh dan terbitkan ujian](images/ujian-terbitkan.png)

### Unduh

- **Kisi-kisi .docx**
- **Soal format upload CBT .docx**, mengikuti template upload aplikasi CBT sekolah: tabel **JENIS 1** (Pilihan Ganda, opsi A–E), **JENIS 2** (PG Kompleks), **JENIS 3** (Menjodohkan dengan kode baris dan kolom), **JENIS 4** (Isian Singkat), dan **JENIS 5** (Uraian). Kunci jawaban ditandai `v`, dan gambar soal ikut masuk ke kolom SOAL. File ini bisa langsung diupload ke aplikasi CBT.

![Contoh isi file upload CBT](images/ujian-file-cbt.png)

### Jalankan ujian online

Pilih kelas, jadwal buka/tutup (WIB), dan durasi, lalu **Terbitkan**. Setiap kelas mendapat satu kuis ujian dengan aturan:

- **Satu kali pengerjaan**, jawaban dan nilai baru terlihat setelah dikumpulkan.
- **Nilai 0–100 mengikuti bobot.** Bobot setiap bentuk soal dibagi rata ke soal-soalnya. Contoh: PG 20 soal dengan bobot 50% → setiap soal PG bernilai 2,5 poin.
- **Skor parsial** untuk PG Kompleks (setiap centang benar menambah skor, centang salah menguranginya) dan Menjodohkan (setiap pernyataan yang benar mendapat bagiannya).
- **Uraian** dinilai guru dari halaman hasil kuis.

Ujian belum bisa diterbitkan kalau masih ada baris tanpa soal, soal yang masih **perlu gambar**, atau jumlah bobotnya bukan 100%. Daftarnya muncul di kotak **Belum siap diterbitkan**.

Hasil ujian online dilihat seperti kuis biasa: dari **Kuis** atau dari daftar **Sudah dikirim ke** di halaman ujian. Jadwalnya juga bisa diubah dari menu Kuis.

> Mengubah isi soal di Bank Soal ikut mengubah soal di ujian yang sudah diterbitkan. Menambah atau menghapus baris kisi-kisi tidak; terbitkan ulang untuk itu.

## Tampilan siswa

Siswa mengerjakan ujian dari menu **Kuis**, sama seperti kuis biasa. Lihat [Jenis soal di Panduan Siswa](Panduan-Siswa#kuis).

![Soal menjodohkan Benar/Salah dengan gambar not balok](images/ujian-siswa-menjodohkan.png)

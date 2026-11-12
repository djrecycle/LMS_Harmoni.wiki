# Panduan Guru

Menu guru: **Dashboard**, **Kelas & Siswa**, **Materi**, **Bank Soal**, **Kuis**, **Ujian**, **Materi Latihan**, **Lagu Piano**, **Generator AI**, **Perangkat Ajar**, **Jadwal Guru**, **Jurnal Guru**, **Kalender Pendidikan**, **Profil**, dan **Pengaturan AI**.

> 🎬 Lebih suka menonton? Lihat [Tutorial Guru](Tutorial-Guru).

Akun guru baru harus disetujui Super Admin dulu. Lihat [Status akun guru](Daftar-dan-Masuk#status-akun-guru).

## Dashboard

Ringkasan kelas, siswa yang **belum mengerjakan** kuis, aktivitas terbaru, dan tombol pintas. Saat ada jam pelajaran sesuai [Jadwal Guru](AI-dan-Administrasi#jadwal-guru), muncul tombol **Mulai Live Class**.

## Kelas dan siswa

**Membuat kelas:** **Kelas & Siswa** → **Kelas baru** → isi nama kelas → simpan. **Kode undangan** dibuat otomatis.

**Memasukkan siswa ke kelas**, pilih salah satu:

| Cara | Langkah |
|---|---|
| Kode undangan | Bagikan kode undangan. Siswa yang sudah punya akun memasukkannya di Beranda mereka |
| Tambah siswa manual | Buka kelas → **Tambah siswa manual** → isi nama, username, dan password |
| Unggah massal dari Excel | **Kelas & Siswa** → **Upload kelas & siswa** → unduh template `.xlsx` → isi nama kelas, nama siswa, username, password (boleh kosong, nanti dibuat otomatis) → unggah. Maksimal 300 baris sekali unggah. Kelas yang belum ada dibuat otomatis |

Siswa yang dibuatkan akun login memakai **username**. Kalau mereka lupa password, buka kelas lalu pakai **Reset kata sandi**. Password baru hanya ditampilkan sekali, jadi langsung catat atau bagikan.

Dari halaman kelas, kamu juga bisa membuat kode undangan baru, mengeluarkan siswa, melihat progres tiap siswa, dan membuka **Lihat sebagai siswa** (lihat [Siswa Uji](Peran-dan-Akun#siswa-uji-mode-siswa)).

## Materi

1. **Materi** → buat materi baru.
2. Tulis isi materi di editor (format Markdown, ada tombol bantu), lalu sisipkan gambar, audio, atau video. Video juga bisa berupa tautan YouTube/Vimeo.
3. Pilih kelas dan **tanggal terbit**. Materi yang tanggal terbitnya hari ini muncul di "Materi Hari Ini" siswa. Materi dengan tanggal yang akan datang belum terlihat oleh siswa.
4. Gunakan **Pratinjau** untuk melihat tampilan siswa.

> Ruang upload setiap guru dibatasi (bawaan 500 MB). Kalau penuh, hapus file yang tidak terpakai atau minta tambahan ruang ke Super Admin.

## Bank Soal

Kumpulan soal yang bisa dipakai ulang di banyak kuis, dikelompokkan per **TP / Topik**, kelas, dan semester.

| Jenis soal | Keterangan |
|---|---|
| Pilihan ganda, isian, benar/salah | Bisa diberi gambar. Isian tanpa kunci jawaban dinilai manual |
| Pilihan ganda kompleks | Beberapa pilihan bisa benar; siswa mencentang semuanya. Skor **parsial**: centang benar menambah, centang salah mengurangi |
| Menjodohkan | Pernyataan (baris) dijodohkan dengan jawaban (kolom). Tombol **Benar / Salah** dan **Ya / Tidak** mengisi kolom untuk soal tabel B/S atau Ya/Tidak. Skor parsial per pernyataan |
| Uraian / Essai | Siswa menulis jawaban panjang, selalu dinilai guru. Contoh jawaban / pedoman penskoran bisa diisi |
| Soal suara | Unggah klip audio, **atau** biarkan aplikasi membunyikan nada, interval, atau tempo |
| Soal video | Siswa menonton video lalu menjawab |
| Soal piano (MIDI) | Mode **melodi** (urutan nada) atau **akor** (urutan bebas). Bisa mengabaikan oktaf, dan bisa memutar contoh untuk latihan "dengar lalu ulangi" |

**Gambar soal** bisa diunggah dari file, atau dibuat dari **notasi** (not balok / not angka) yang ditulis sebagai teks, dengan pratinjau langsung lalu **Jadikan gambar soal**. Cara penulisannya ada di halaman [Ujian](Ujian#soal-bergambar-not-balok-dan-not-angka). Soal juga bisa diberi **Level kognitif** (C1–C6).

Soal yang sudah pernah dijawab siswa tidak bisa dihapus, supaya nilai tidak hilang.

## Kuis

1. **Kuis** → buat kuis baru → pilih soal dari bank soal.
2. Atur kelas, jadwal buka/tutup, **batas waktu**, **jumlah percobaan**, dan apakah siswa langsung melihat benar/salah per soal.
3. Gunakan **Pratinjau** untuk mencoba kuis, lalu terbitkan.
4. Buka kuis untuk melihat siapa yang sudah mengerjakan, jawaban tiap siswa, dan rekamannya. Soal yang perlu dinilai manual ditandai.

## Ujian

Untuk ujian sekolah (PSAT, PSAS, PTS) dengan kisi-kisi, bobot per bentuk soal, soal bergambar notasi, dan file upload CBT, pakai menu **Ujian**. Panduan lengkapnya ada di halaman [Ujian](Ujian).

## Materi Latihan dan Lagu Piano

- **Materi Latihan**: lagu, lembar latihan, audio, atau video contoh yang muncul di halaman Latihan siswa di kelas yang dipilih. Ada rekap latihan per siswa.
- **Lagu Piano**: lagu untuk mode "not jatuh" di Piano Virtual siswa. Tulis sendiri di **piano roll**, atau buat dengan AI dari teks perintah, foto partitur, atau file MIDI.

### Skor Siswa (per materi latihan)

**Materi Latihan** → klik **Skor Siswa** di materi yang dipilih. Halaman ini menampilkan skor siswa saat memainkan lagu dari materi itu dalam mode **Bermain**:

- Berapa siswa yang sudah bermain dan **rata-rata skor terbaik**.
- Untuk setiap siswa: jumlah percobaan, skor **terbaik** dan **terakhir**, serta **Semua percobaan** (tempo, tanggal, dan jumlah kesalahan).
- Kalau materi dibagikan ke beberapa kelas, skor bisa disaring per kelas.

Hanya mode **Bermain** yang dinilai. Mode **Latihan** tidak dicatat.

![Halaman Skor Siswa](images/skor-siswa.png)

### Rekap praktik (per kelas)

**Kelas & Siswa** → buka kelas → **Rekap praktik**. Satu baris untuk setiap siswa, dengan skor terbaik / terakhir per jenis latihan (Ritme, Interval, Akord, Main Lagu, dan lainnya) dan tanggal terakhir berlatih.

- Pilih periode: **7**, **30**, atau **90 hari terakhir**, atau **Semua waktu**.
- Klik **lagu** di bawah nama siswa untuk melihat skor tiap lagu.
- Siswa yang belum berlatih ditandai **Belum mengerjakan praktik**.
- **Unduh CSV** untuk mengolah rekap di Excel.

Rekap ini mencakup menu Latihan, lagu Piano Virtual (mode Bermain), materi, dan materi latihan.

![Halaman Rekap praktik](images/rekap-praktik.png)

## Nilai & Rapor

- Rekap nilai dibuat otomatis dari hasil kuis. Nilai satu kuis = **percobaan terbaik** siswa (0–100).
- Untuk ujian yang diterbitkan dari menu **Ujian**, nilainya mengikuti **bobot** setiap bentuk soal. Lihat [Ujian](Ujian#jalankan-ujian-online).
- Buka siswa untuk melihat jawaban, rekaman, dan progresnya. Nilai otomatis bisa diubah manual.
- Unduh rekap sebagai **CSV**, atau cetak / simpan sebagai PDF lewat menu cetak browser.

## Live Class

Saat jam pelajaran (sesuai Jadwal Guru), klik **Mulai Live Class** di Dashboard. Halaman Live Class menampilkan:

- Siswa yang **sedang online** dan materi yang sedang mereka buka.
- Tombol **Bagikan materi sekarang** untuk membuka materi ke kelas saat itu juga.
- Siapa saja yang **sudah** dan **belum** membuka materi yang dibagikan.

Data diperbarui otomatis.

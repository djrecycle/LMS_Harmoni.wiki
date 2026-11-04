# Peran dan Akun

Setiap akun punya satu peran. Peran menentukan menu dan halaman yang bisa dibuka.

| | Super Admin | Guru | Siswa |
|---|:---:|:---:|:---:|
| Jumlah | Satu orang | Banyak | Banyak |
| Cara mendapat akun | Guru pertama yang mendaftar | Daftar sendiri, lalu disetujui Super Admin | Daftar sendiri, atau dibuatkan oleh guru |
| Kelas, materi, kuis, nilai | ✅ | ✅ | Hanya milik kelasnya |
| Fitur AI | ✅ (bisa memakai AI server) | ✅ (memakai API key sendiri) | ❌ |
| Batas ruang upload | Tanpa batas | Ada (bawaan 500 MB) | Hanya rekaman latihan |
| Kelola Guru, Status Server, Pengunjung | ✅ | ❌ | ❌ |

## Super Admin

- Akun **guru pertama** yang mendaftar di sebuah instalasi otomatis menjadi Super Admin dan langsung aktif.
- Hanya ada **satu** Super Admin, dan perannya tidak bisa dipindahkan ke akun lain lewat aplikasi.
- Super Admin bisa melakukan semua yang bisa dilakukan guru, ditambah menu khusus. Lihat [Panduan Super Admin](Panduan-Super-Admin).

## Guru

- Mendaftar dengan formulir atau akun Google, dan **wajib mengisi nama sekolah**.
- Setelah mendaftar, status akun **menunggu persetujuan**. Guru belum bisa memakai aplikasi sampai Super Admin menyetujuinya. Lihat [Status akun guru](Daftar-dan-Masuk#status-akun-guru).
- Setiap guru hanya melihat kelas, siswa, materi, dan kuis **miliknya sendiri**. Guru lain tidak bisa melihatnya.
- Fitur AI memakai **API key milik guru sendiri** (Gemini atau Anthropic). Lihat [AI dan Administrasi](AI-dan-Administrasi#pengaturan-ai).

## Siswa

Ada dua jenis akun siswa, yang fiturnya sama persis:

| Jenis | Dibuat oleh | Login dengan | Lupa password |
|---|---|---|---|
| Akun email | Siswa sendiri lewat halaman Daftar | Email + password | Bisa reset lewat email |
| Akun username | Guru (manual atau unggah Excel) | Username + password | Minta guru mereset password |

Siswa hanya melihat materi yang **sudah terbit** di kelasnya, kuis kelasnya, serta nilai dan rekamannya sendiri. Siswa tidak punya fitur AI.

## Siswa Uji (Mode Siswa)

Setiap guru punya **siswa uji** untuk mencoba tampilan siswa di kelasnya sendiri, tanpa harus membuat akun siswa palsu.

- Buka **Kelas & Siswa** → pilih kelas → **Lihat sebagai siswa**.
- Selama Mode Siswa aktif, ada pita penanda di atas layar. Kuis dan latihan yang dikerjakan **tidak dihitung** di nilai atau laporan.
- Klik **Kembali jadi guru** untuk keluar. Tombol **Reset data uji** menghapus kuis, skor latihan, dan rekaman siswa uji.

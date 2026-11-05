# Panduan Super Admin

Super Admin adalah **guru pertama** yang mendaftar di sebuah instalasi. Selain semua fitur guru, Super Admin punya tiga menu khusus: **Kelola Guru**, **Status Server**, dan **Pengunjung**. Guru lain tidak bisa membuka menu ini.

## Kelola Guru

![Halaman Kelola Guru](images/kelola-guru.png)

### Pengaturan pendaftaran

| Pengaturan | Fungsi |
|---|---|
| **Pendaftaran guru** (Buka/Tutup) | Kalau ditutup, tidak ada guru baru yang bisa mendaftar. Akun siswa tetap dibuat oleh guru seperti biasa |
| **Jumlah guru maksimal** | Tidak termasuk Super Admin. Guru yang menunggu dan dinonaktifkan ikut dihitung. Bawaan: 20 |
| **Ruang upload per guru (MB)** | Batas file gambar, audio, dan video per guru. Bawaan: 500 MB. Bisa diubah per guru |

### Mengelola guru

Daftar guru bisa dicari (nama, email, sekolah) dan disaring per status. Untuk setiap guru terlihat sekolah, jumlah kelas, siswa, materi, dokumen, pemakaian ruang upload, dan apakah AI-nya sudah siap.

| Aksi | Hasil |
|---|---|
| **Setujui** | Guru yang menunggu bisa langsung memakai aplikasi |
| **Tolak & hapus** | Untuk guru yang menunggu: menolak pendaftaran dan menghapus akunnya |
| **Nonaktifkan** | Guru tidak bisa masuk ke fitur guru. Datanya tetap aman |
| **Aktifkan lagi** | Membuka kembali akun yang dinonaktifkan |
| **Ruang upload khusus (MB)** | Memberi batas ruang upload tersendiri untuk guru itu |
| **Hapus** | Menghapus guru beserta **semua** kelas, materi, kuis, dan filenya. Tidak bisa dibatalkan |

Periksa nama sekolah dan email sebelum menyetujui guru baru.

## Status Server

![Halaman Status Server](images/status-server.png)

Menampilkan kondisi VPS saat ini, diperbarui otomatis setiap 10 detik:

- **CPU**, **RAM**, dan **Disk** dalam persen, dengan label **Normal** (di bawah 70%), **Sibuk** (70–90%), atau **Sangat sibuk** (di atas 90%).
- Beban CPU 1/5/15 menit, swap, dan cache Linux. Cache Linux tidak dihitung sebagai RAM terpakai, karena dilepas otomatis saat dibutuhkan.
- Lama server dan aplikasi menyala, memori aplikasi, ukuran database, dan jenis prosesor.

Tombol **Bersihkan cache aplikasi** membuat semua halaman dibuat ulang dan mengosongkan folder cache Next.js. Tidak ada data yang hilang. Tombol ini berguna kalau tampilan terasa "nyangkut" setelah pembaruan.

## Pengunjung

![Halaman Pengunjung](images/pengunjung.png)

Menampilkan siapa yang sedang memakai situs:

- **Sedang online**: aktif dalam 5 menit terakhir, dipisah guru, siswa, dan tamu (belum login).
- Jumlah **halaman dibuka** dan **pengunjung berbeda** dalam 1 jam terakhir, serta **pengunjung hari ini**.
- **Grafik per menit** selama 60 menit terakhir dan **halaman yang paling sering dibuka**.
- Daftar orang yang online: nama atau jenis perangkat, IP (angka terakhir disembunyikan), halaman yang sedang dibuka, dan kapan terakhir aktif.
- **Bot** (mesin pencari, pratinjau tautan WhatsApp) dihitung terpisah.

Data pengunjung hanya disimpan di memori server, jadi **mulai dari nol lagi setiap kali aplikasi diperbarui atau dijalankan ulang**. Membuka halaman yang sama berulang kali dalam 1 menit hanya dihitung sekali.

## Pengaturan AI Super Admin

![Halaman Pengaturan AI Super Admin](images/pengaturan-ai-admin.png)

Di **Pengaturan AI**, Super Admin mengatur AI milik server: penyedia bawaan (termasuk Claude Code dan Ollama kalau terpasang), API key server, model, dan batas pemakaian harian. Pengaturan ini hanya berlaku untuk Super Admin. Guru lain memakai key masing-masing.

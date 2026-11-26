# EduTask Online — HP & Laptop (Railway)

Versi ini menerima unggahan **maksimal 25 MB per file**. Validasi dilakukan di browser dan di backend; server menolak file melebihi batas dengan HTTP 413. UI sudah responsif dan memiliki navigasi bawah untuk HP.

## A. Unggah source ke GitHub

1. Ekstrak ZIP, masuk ke folder `edutask-web` yang berisi `app.py`, `requirements.txt`, dan `Dockerfile`.
2. Buat repositori GitHub baru **Private** (direkomendasikan). Unggah isi folder, bukan ZIP. **Jangan upload `.env`, `edutask.db`, folder `.venv`, atau isi folder `uploads`.**
3. Alternatif: gunakan GitHub Desktop untuk publikasi repositori privat.

## B. Jalankan di Railway

1. Daftar/login https://railway.com dan hubungkan GitHub.
2. New Project → Deploy from GitHub repo → pilih repositori EduTask. Railway akan menggunakan Dockerfile yang tersedia.
3. Di service Railway, buka Variables dan atur:
   - `ADMIN_EMAIL` = email admin Anda
   - `ADMIN_PASSWORD` = password unik yang panjang dan kuat (jangan bagikan)
   - `COOKIE_SECURE` = `true`
   - `DATA_DIR` = `/data`
4. Di service, tambahkan **Volume** dengan mount path persis `/data`. Penting: volume menjaga file tugas dan `edutask.db` tetap ada saat deploy/restart. **Tambahkan volume sebelum mulai digunakan peserta.**
5. Gunakan **1 replica / 1 worker** untuk SQLite dengan volume ini.
6. Deploy/redeploy hingga status sehat. Settings → Networking → **Generate Domain** untuk membuat alamat HTTPS publik. Buka alamat tersebut di Chrome HP atau laptop.
7. Login menggunakan akun admin yang dibuat pada inisialisasi database pertama kali. Buat tugas, lalu peserta dapat mendaftar dan upload.

> Catatan penting: Akun admin diinisialisasi **hanya saat database masih kosong**. Mengubah environment `ADMIN_EMAIL` / `ADMIN_PASSWORD` sesudah akun admin tercipta tidak otomatis mengganti kredensial lama.

## C. Cara akses dari HP & laptop

- HP Android: buka Chrome dan masukkan URL HTTPS Railway; opsional menu ⋮ → Add to Home screen.
- iPhone: buka Safari dan URL yang sama; Share → Add to Home Screen.
- Laptop: Chrome/Edge/Firefox dan URL yang sama.
- Komputer rumah **tidak perlu tetap menyala** jika menggunakan hosting cloud.
- File login dan tugas tersinkron karena semua perangkat mengakses backend/database hosting yang sama.

## D. Perhatian sebelum penggunaan publik

- Hosting dan persistent volume dapat berbiaya; cek harga dan kuota terbaru penyedia.
- Batas 25 MB adalah **per file**, bukan kapasitas total penyimpanan. Misalnya 100 peserta × 25 MB ≈ 2,5 GB untuk satu ronde pengumpulan, di luar riwayat/backup.
- Lakukan **backup teratur** data `/data/edutask.db` dan `/data/uploads`; snapshot volume bukan pengganti strategi backup yang diuji.
- Sistem saat ini memberi pendaftaran peserta mandiri. Untuk internal perusahaan, idealnya registrasi dibatasi undangan atau disetujui admin, dengan kebijakan penghapusan data dan akses berbasis departemen.
- File di-download hanya oleh admin/pemilik, tetapi unggahan tetap perlu antivirus/content scanning untuk penggunaan publik skala besar.
- Jangan gunakan contoh password, jangan taruh kredensial di GitHub. Gunakan domain HTTPS dan `COOKIE_SECURE=true`.
- Tidak disarankan untuk deployment multi-replica dengan SQLite. Jika pengguna tumbuh besar, migrasikan ke PostgreSQL dan object storage.

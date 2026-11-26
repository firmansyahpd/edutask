# EduTask — Website Pengumpulan Tugas

Website responsif dengan **login, akun peserta, admin, pengumpulan file, deadline, review/feedback, dan kalender**. Desain terinspirasi dashboard modern putih–biru. Tidak memerlukan Node.js atau langkah build frontend.

## Teknologi
- **Frontend/UI:** HTML, CSS, JavaScript (tanpa framework, langsung di browser)
- **Backend:** Python + FastAPI
- **Database:** SQLite (`edutask.db`, dibuat otomatis di `DATA_DIR`)
- **Penyimpanan file:** folder `uploads/` di `DATA_DIR`
- **Autentikasi:** hash password PBKDF2-SHA256, cookie session HttpOnly/SameSite, CSRF token, kontrol akses admin/peserta

## 1. Instalasi di Windows

1. Instal **Python 3.11 atau lebih baru** dari https://www.python.org/downloads/ (centang **Add python.exe to PATH**).
2. Ekstrak ZIP ke satu folder, misalnya `C:\edutask-web`.
3. Buka **PowerShell/Terminal** di folder hasil ekstraksi.
4. Jalankan:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

> Jika PowerShell menolak aktivasi, gunakan Command Prompt: `.venv\Scripts\activate.bat` atau jalankan ` .venv\Scripts\python.exe -m pip install -r requirements.txt` tanpa aktivasi.

5. **Atur admin:** salin `.env.example` menjadi `.env` dan ubah `ADMIN_EMAIL` serta `ADMIN_PASSWORD` yang kuat. **Catatan:** file `.env` dibaca otomatis hanya jika dijalankan dengan argumen `--env-file .env` seperti perintah di bawah (uvicorn memerlukan `python-dotenv` untuk opsi tersebut). Cara paling mudah: atur variabel environment di PowerShell:

```powershell
$env:ADMIN_EMAIL='admin@perusahaan.com'
$env:ADMIN_PASSWORD='PasswordKuatMinimal12Karakter!'
python -m uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

6. Buka browser: **http://127.0.0.1:8000**.
7. Login sebagai admin menggunakan email/password yang diatur saat **server pertama kali dijalankan**. Jika belum mengatur environment, akun demo lokal adalah `admin@edutask.local` / `GantiPasswordAdmin123!` — **WAJIB ubah sebelum penggunaan riil**. Untuk mengubah password admin pada instalasi yang sudah dipakai, lihat catatan di bawah.

## 2. Instalasi macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export ADMIN_EMAIL='admin@perusahaan.com'
export ADMIN_PASSWORD='PasswordKuatMinimal12Karakter!'
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Buka `http://127.0.0.1:8000`.

## 3. Cara pemakaian

**Admin:** login → klik **Buat Tugas** → isi judul, kategori, instruksi, deadline → simpan. Klik **Lihat Pengumpulan** untuk membuka daftar file peserta → unduh file → klik **Beri Feedback** → pilih **Diterima** atau **Perlu Revisi**.

**Peserta:** klik **Daftar sebagai peserta** → registrasi → pilih tugas → **Kumpulkan** → pilih file → **Kirim Tugas**. File yang sudah diunggah dapat diunduh kembali. Jika reviewer meminta revisi, peserta dapat mengunggah file baru.

**Status:** Belum Submit, Terlambat, Terkumpul, Perlu Revisi, Diterima. Kalender otomatis menandai deadline bulan berjalan.

## 4. Struktur folder

```text
edutask-web/
├── app.py                 # API backend + autentikasi + database
├── requirements.txt       # dependensi Python
├── static/
│   ├── index.html         # tampilan dan form login
│   ├── style.css          # desain responsif
│   └── app.js             # interaksi frontend dan API
├── uploads/               # berkas upload (terbentuk otomatis)
├── edutask.db             # database (terbentuk otomatis)
└── README.md
```

## 5. Ubah desain / UI

- **Warna, jarak, kartu:** edit `static/style.css` (warna utama `#1454e8`).
- **Teks, menu dan layout:** edit `static/index.html`.
- **Interaksi dan API calls:** edit `static/app.js`.
- **Validasi, role, struktur database:** edit `app.py`.
- Dengan `--reload`, perubahan Python memicu restart. Untuk CSS/JS cukup refresh browser.

## 6. Cara kerja backend

- `POST /api/auth/register` — buat akun peserta
- `POST /api/auth/login` — login
- `GET /api/auth/me` — cek sesi
- `POST /api/auth/logout` — logout
- `GET /api/tasks` — ambil tugas
- `POST /api/tasks` — admin membuat tugas
- `DELETE /api/tasks/{id}` — admin menghapus tugas
- `POST /api/tasks/{id}/submit` — peserta upload file (multipart)
- `GET /api/tasks/{id}/submissions` — admin melihat pengumpulan
- `POST /api/submissions/{id}/feedback` — admin memberi review
- `GET /api/submissions/{id}/download` — file dapat diunduh oleh pemilik atau admin

## 7. Gunakan secara online lewat HP dan laptop

**Lihat `PANDUAN-ONLINE.md` untuk petunjuk Railway langkah demi langkah**, termasuk GitHub, environment variables, volume permanen `/data`, dan URL publik HTTPS. Folder `Dockerfile`/`railway.json` sudah disiapkan. Upload maksimal **25 MB per file** (validasi browser + backend). Pada HP tersedia navigasi bawah.

## 8. Pemasangan online alternatif (server/VPS)

Ini merupakan **starter project untuk intranet/demo**. Jangan mengekspos langsung ke internet tanpa hardening tambahan:

1. Pakai VPS Linux dengan Python 3.11+, unggah kode, pasang dependensi, dan tetapkan admin/password lewat environment.
2. Gunakan web server reverse proxy (Caddy atau Nginx), aktifkan **HTTPS** dan set `COOKIE_SECURE=true`.
3. Jalankan dengan supervisor/systemd, misalnya `uvicorn app:app --host 127.0.0.1 --port 8000` (tanpa `--reload`).
4. Backup rutin `edutask.db` **dan** folder `uploads/`. Untuk backup saat layanan aktif, gunakan SQLite backup API atau jeda penulisan; jangan sekadar menyalin database secara sembarang.
5. Tambahkan pemindaian malware file, pembatasan upload di reverse proxy, pengaturan akun/role berbasis undangan, audit trail, pengamanan brute force terdistribusi, email verification/password reset, dan penyimpanan file terkelola sebelum melayani data organisasi secara publik.
6. Untuk beban banyak pengguna, pertimbangkan PostgreSQL, object storage, monitoring, dan pembatasan rate di proxy.

**Penting:** mengganti `ADMIN_PASSWORD` di environment **tidak mengubah** password akun admin yang sudah tersimpan. Untuk instalasi uji coba yang belum berisi data, matikan server, hapus `edutask.db`, lalu jalankan ulang dengan credential baru (semua data database lama terhapus; file di `uploads/` perlu dibersihkan terpisah). Pada instalasi yang sudah dipakai, gunakan skrip administrasi yang aman untuk mengubah hash password di database, bukan menghapus database.

## 9. Batasan versi ini

- Admin membuat tugas untuk **semua peserta**, bukan per kelompok.
- User hanya dapat mendaftar dengan role **peserta**; akun admin dibuat dari konfigurasi awal.
- Registrasi terbuka bila server dapat diakses; disarankan nonaktifkan sebelum deployment publik jika hanya karyawan internal.
- Tidak ada email reminder, SSO, ekspor Excel, maupun pengelolaan kelas.
- Pengumpulan pertama tidak diizinkan setelah deadline, tetapi revisi dari pengumpulan yang sudah ada tetap diizinkan.

## Lisensi penggunaan

Contoh kode ini dapat disesuaikan dan digunakan untuk kebutuhan internal Anda.

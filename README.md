# EduTask — Admin, Peserta, dan Pengunjung (v2)

Website pengumpulan tugas dengan FastAPI + SQLite + frontend HTML/CSS/JavaScript. Upload per file maksimal **25 MiB (26.214.400 byte)**.

## Fitur dan peran

| Aksi | Admin login | Peserta login | Pengunjung tanpa login |
|---|---|---|---|
| Lihat daftar tugas/instruksi | Ya | Ya | Ya |
| Download lampiran instruksi publik | Ya | Ya | Ya |
| Buat atau hapus tugas | Ya | Tidak | Tidak |
| Unggah/ganti lampiran instruksi | Ya | Tidak | Tidak |
| Mengirim file jawaban | Tidak | Ya | Tidak |
| Baca / download file jawaban peserta | Semua (untuk review) | Milik sendiri | Tidak |
| Beri feedback | Ya | Tidak | Tidak |

File jawaban peserta sengaja **tidak bisa diakses pengunjung** demi privasi. Pengunjung hanya membaca instruksi dan file lampiran yang secara sengaja dipublikasikan oleh admin.

## Cara menjalankan lokal

1. `py -m venv .venv`
2. `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` (Windows)
3. Di PowerShell tentukan `ADMIN_EMAIL` dan `ADMIN_PASSWORD` (password kuat minimal 12 karakter).
4. `.\.venv\Scripts\python.exe -m uvicorn app:app --reload`
5. Buka `http://127.0.0.1:8000`.

## Railway

- Simpan file `app.py`, `requirements.txt`, `Dockerfile`, `railway.json`, `index.html`, `style.css`, dan `app.js` di **root repository**.
- Di Railway Variabel: `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `DATA_DIR=/data`, `COOKIE_SECURE=true`.
- Mount Volume di `/data` untuk menyimpan database dan file secara permanen; lakukan backup teratur.
- Railway → service → Settings → Networking → Generate Domain.
- Push perubahan GitHub untuk deploy versi terbaru. Refresh website `Ctrl+Shift+R`.

## Mengapa tidak ada tombol kumpulkan?

Tombol Kumpulkan muncul **setelah admin membuat tugas**. Sebagai admin klik `+ Buat Tugas`. Setelah tugas dibuat, admin dapat menambahkan lampiran instruksi lewat `Upload Instruksi`. Peserta login dapat mengirim jawaban lewat tombol `Kumpulkan` pada tugas tersebut.

## Pemutakhiran dari versi sebelumnya

Skema database lama dimigrasikan otomatis hanya dengan menambah kolom lampiran tugas. **Jangan hapus Railway Volume atau database lama**. Bila data lama dibuat tanpa volume permanen, pastikan backup dahulu. Kata sandi `ADMIN_PASSWORD` yang diubah pada Railway tidak mereset password admin lama secara otomatis.

**Perhatian keamanan:** Lampiran instruksi adalah file publik. Jangan isi data sensitif. Sebelum pemakaian organisasi skala besar, pertimbangkan audit keamanan, mekanisme reset password, persetujuan akun peserta, antivirus upload, rate limiting terdistribusi, backup, dan kebijakan retensi data.

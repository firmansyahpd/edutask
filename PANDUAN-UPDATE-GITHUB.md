# EduTask v2 — update GitHub dan Railway

## Mengapa upload sebelumnya tidak ada?
Admin harus membuat tugas terlebih dahulu. Setelah tugas dibuat, akun peserta melihat tombol Kumpulkan.

## Role & keamanan
- Admin (login): membuat/menghapus tugas, upload file instruksi publik, review, download pengumpulan.
- Peserta (daftar/login): membaca tugas, download instruksi, upload jawaban maksimal 25 MB, mengunduh jawaban sendiri.
- Pengunjung tanpa login: tekan **Lihat daftar tugas tanpa login**; hanya membaca tugas dan mengunduh file instruksi yang dipublikasikan admin. **Tidak dapat melihat pengumpulan peserta**, tidak dapat upload/edit.

## Pembaruan repository GitHub (penting)
File `app.py`, `Dockerfile`, `requirements.txt`, `railway.json`, `index.html`, `style.css`, `app.js` berada langsung di root repository (sesuai struktur GitHub yang muncul pada Diagnose Railway sebelumnya).

1. Cadangkan database dan berkas di Railway Volume sebelum update.
2. Di GitHub repository `edutask`, ganti file yang bernama sama dengan versi terbaru (jangan menghapus database atau volume Railway). Pastikan struktur tetap di root.
3. Commit changes. Railway deploy otomatis jika GitHub terhubung.
4. Pastikan Variables `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `DATA_DIR=/data`, `COOKIE_SECURE=true`.
5. Tambahkan dan mount Volume pada `/data` sebelum memakai aplikasi secara nyata.
6. Setelah deploy Active, refresh website dengan Ctrl+Shift+R agar JavaScript terbaru dimuat.
7. Login admin, klik **+ Buat Tugas** -> isi judul/kategori/instruksi/deadline; di kartu tugas klik **Upload Instruksi** untuk unggah file yang boleh dibaca semua orang.
8. Logout dan pilih **Lihat daftar tugas tanpa login** untuk menguji guest.
9. Daftar sebagai peserta, pilih **Kumpulkan** pada tugas yang sudah dibuat -> upload jawaban (maksimal 25 MB).

**PENTING**: Gunakan ZIP untuk memperbarui kode, **bukan** menghapus project atau database. `ADMIN_PASSWORD` tidak otomatis me-reset admin lama pada database yang sudah ada. File pengumpulan peserta bersifat privat; guest hanya dapat unduh file instruksi yang memang dipublikasikan admin.

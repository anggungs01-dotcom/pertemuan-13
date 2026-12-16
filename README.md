## Fitur (Pertemuan 13)

- Login berbasis tabel users dengan password_verify() dan prepared statement
- Session aman: ID session diganti setelah login, cookie HttpOnly + SameSite, logout otomatis setelah 30 menit tidak aktif
- Kunci sementara 60 detik setelah 5 kali gagal login
- Logout lewat POST + token CSRF
- Semua halaman dilindungi auth guard (wajib_login)
- Hak akses admin dan petugas (wajib_admin): hanya admin yang bisa menghapus barang dan membuka data pengguna
- Layout modular (header, sidebar, footer) dan dashboard sesuai pengguna yang login

## Akun Demo

| Username | Password   | Role    |
|----------|------------|---------|
| admin    | admin123   | admin   |
| petugas  | petugas123 | petugas |

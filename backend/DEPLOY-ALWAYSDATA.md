# Deploy Backend Tani Casual ke alwaysdata

Ganti `AKUN` dengan nama akun alwaysdata Anda dan `URL-VERCEL` dengan alamat frontend di Vercel
(contoh `https://tanicasual.vercel.app`, tanpa garis miring di akhir).

Repo ini monorepo: Laravel ada di folder `backend/`, jadi **Document root harus menunjuk ke `backend/public`**.

## 1. Siapkan di panel alwaysdata (admin.alwaysdata.com)

1. **Databases > MySQL > Add a database**
   - Nama: `AKUN_tanicasual` (alwaysdata otomatis memberi awalan akun)
   - Buat juga **user** MySQL (Databases > Users) dengan kata sandi kuat, lalu beri hak penuh ke database tadi.
   - Catat: host (`mysql-AKUN.alwaysdata.net`), nama database, user, kata sandi.
2. **Web > Sites** (pakai site bawaan `AKUN.alwaysdata.net` atau Add a site)
   - Type: **PHP**
   - PHP version: **8.3 atau lebih baru** (wajib, Laravel 13 butuh PHP ^8.3)
   - Root directory: `/www/tanicasual/backend/public`
   - Pastikan **HTTPS** aktif (alwaysdata memberi sertifikat otomatis; aktifkan "Force HTTPS").
3. **Remote access > SSH**: aktifkan SSH untuk akun Anda (Advanced > SSH), agar bisa menjalankan `composer` dan `artisan`.

## 2. Ambil kode ke server

Masuk lewat SSH:

```bash
ssh AKUN@ssh-AKUN.alwaysdata.net
cd ~/www
git clone https://github.com/PPSI-4KA21-PTA26-27/Kelompok-6.git tanicasual
cd tanicasual/backend
composer install --no-dev --optimize-autoloader
```

Jika repo privat, pakai Personal Access Token GitHub di URL clone, atau unggah lewat SFTP.

## 3. Isi `.env` produksi

```bash
cp .env.example .env
nano .env
```

Ubah nilai berikut (sisanya boleh tetap):

```env
APP_NAME="Tani Casual"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://AKUN.alwaysdata.net
APP_LOCALE=id
APP_FALLBACK_LOCALE=id
APP_FAKER_LOCALE=id_ID

LOG_LEVEL=error

DB_CONNECTION=mysql
DB_HOST=mysql-AKUN.alwaysdata.net
DB_PORT=3306
DB_DATABASE=AKUN_tanicasual
DB_USERNAME=AKUN_namauser
DB_PASSWORD=ISI_KATA_SANDI_DB

FRONTEND_URL=URL-VERCEL
SANCTUM_EXPIRATION=120

ADMIN_NAME="Admin Tani Casual"
ADMIN_EMAIL=email-admin-asli@contoh.com
ADMIN_PASSWORD=KATA_SANDI_ADMIN_BARU_YANG_KUAT
```

Catatan:
- `APP_URL` harus alamat alwaysdata (HTTPS) karena dipakai membentuk URL foto produk.
- `FRONTEND_URL` harus persis sama dengan alamat Vercel (skema `https://`, tanpa `/` di akhir), kalau tidak CORS menolak.
  Bila punya beberapa alamat (misalnya domain sendiri), pisahkan dengan koma.
- `ADMIN_PASSWORD` jangan memakai kata sandi lokal/bawaan.

## 4. Jalankan perintah Laravel

```bash
php artisan key:generate --force
php artisan migrate --force
php artisan db:seed --force          # AdminSeeder + ProfilSeeder. JANGAN jalankan ProdukContohSeeder di produksi
php artisan storage:link
chmod -R 775 storage bootstrap/cache
php artisan config:cache
php artisan route:cache
```

`storage:link` wajib agar foto produk bisa diakses. Bila alwaysdata menolak symlink,
buat link lewat panel (Web > Sites > tambah "Static files" untuk `/storage` ke `.../backend/storage/app/public`).

> Setiap kali mengubah `.env`, jalankan `php artisan config:clear` lalu `php artisan config:cache`.

## 5. Hubungkan ke Vercel

Di Vercel, Project > Settings > Environment Variables:

```
VITE_API_URL = https://AKUN.alwaysdata.net/api
```

Lalu **Redeploy** (variabel `VITE_*` hanya terbaca saat build, jadi wajib build ulang).

## 6. Cek hasil

Buka di browser:

- `https://AKUN.alwaysdata.net/api/profil` harus menampilkan JSON.
- `https://AKUN.alwaysdata.net/api/produk` menampilkan `data: []` (kosong, wajar sebelum ada produk asli).
- Buka frontend di Vercel: Beranda dan Katalog tampil tanpa galat CORS (cek Console browser, F12).
- Setelah halaman login admin selesai dibuat: masuk dengan `ADMIN_EMAIL` dan `ADMIN_PASSWORD` yang baru.

## 7. Masalah umum

| Gejala | Penyebab | Perbaikan |
|---|---|---|
| Halaman 500 tanpa pesan | `APP_KEY` kosong atau izin folder | `php artisan key:generate --force`, `chmod -R 775 storage bootstrap/cache`; lihat `storage/logs/laravel.log` |
| Galat CORS di browser | `FRONTEND_URL` beda dengan alamat Vercel | Samakan persis, lalu `config:clear` dan `config:cache` |
| Foto produk tidak tampil | `storage:link` belum ada atau `APP_URL` salah | Ulangi `storage:link`, periksa `APP_URL` |
| 404 di semua rute `/api/...` | Document root bukan `backend/public` | Perbaiki Root directory di Web > Sites |
| `Class not found` / PHP lama | Versi PHP < 8.3 | Ganti PHP version di Web > Sites |
| Frontend masih memanggil localhost | `VITE_API_URL` belum diisi / belum redeploy | Isi variabel di Vercel lalu Redeploy |

## 8. Backup mingguan (KNF-04)

Dari SSH:

```bash
mysqldump -h mysql-AKUN.alwaysdata.net -u AKUN_namauser -p AKUN_tanicasual > backup-$(date +%F).sql
```

Atau lewat panel: Databases > MySQL > phpMyAdmin > Export.

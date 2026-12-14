# CivicPulseApp

CivicPulse adalah aplikasi Flask untuk menerima dan mengelola laporan masalah layanan publik di Kota Kendari. Aplikasi menggunakan model LSTM Keras untuk memprediksi kategori laporan, SQLite sebagai database lokal, dan MySQL sebagai opsi deployment.

Fitur saat ini
Formulir laporan dengan nama, judul, deskripsi, wilayah, lokasi peta, dan foto opsional.
Prediksi ke empat kategori: kerusakan jalan, kebersihan/drainase, taman/ penataan lingkungan, serta listrik/PJU.
Peringatan kemungkinan laporan duplikat dalam radius 100 meter untuk kategori yang sama, berdasarkan laporan terbuka dalam tujuh hari terakhir.
Kode tiket untuk melacak status dan riwayat perubahan laporan.
Halaman publik dengan ringkasan, peta sebaran, distribusi kategori, dan laporan terbaru.
Portal administrator untuk mengubah kategori/status, melihat foto, dan mengunduh ekspor CSV.
Foto JPEG, PNG, atau WebP hingga 5 MB; foto divalidasi dan diubah ukurannya sebelum disimpan.
Kondisi dan batasan yang diketahui
Snapshot database SQLite lokal saat diperiksa pada 1 Desember 2026:

Terdapat 23 laporan dan data telah mencakup keempat kategori.
Ada 22 laporan berstatus Terverifikasi dan satu Menunggu Verifikasi.
Beberapa laporan tentang lampu atau kabel listrik diprediksi sebagai kerusakan jalan dengan confidence sekitar 88–94%.
Status verifikasi saat ini perlu ditafsirkan dengan hati-hati. Kode aplikasi menetapkan status awal Terverifikasi jika confidence prediksi minimal 60%. Artinya, status tersebut belum tentu menunjukkan pemeriksaan petugas. Nilai confidence tinggi juga tidak menjamin kategori benar. Perlakukan kategori model sebagai saran sampai prediksi diuji dengan data berlabel petugas dan alur verifikasi diperjelas.

Angka di atas hanya snapshot database lokal dan dapat berubah; bukan klaim jumlah atau kualitas data production. Belum tersedia automated regression test suite di folder aplikasi.

Menjalankan secara lokal
Gunakan Python 3.12 dengan TensorFlow CPU:

py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# Buat administrator pertama kali; gunakan kata sandi kuat (minimal 12 karakter).
$env:CIVICPULSE_ADMIN_PASSWORD = "<kata-sandi-kuat>"
python app.py
Aplikasi lokal berjalan di http://127.0.0.1:5000. Database SQLite lokal diinisialisasi otomatis saat aplikasi berjalan di luar mode production. Admin pertama dibuat hanya jika belum ada admin di database.

Model memerlukan file civicpulse_lstm.keras, tokenizer.json, dan label_classes.json di folder aplikasi. Metadata model menetapkan panjang urutan masukan 30 token dan harus konsisten dengan output model.

Konfigurasi
Variabel	Fungsi
FLASK_SECRET_KEY	Kunci sesi Flask. Wajib di production dan minimal 32 karakter.
FLASK_ENV	Atur production untuk mode production.
FLASK_DEBUG	Aktifkan debug lokal dengan 1, true, atau yes; jangan aktifkan di production.
CIVICPULSE_ADMIN_PASSWORD	Kata sandi untuk membuat admin pertama; minimal 12 karakter.
CIVICPULSE_ADMIN_EMAIL	Email admin pertama; default admin@civicpulse.id.
CIVICPULSE_ADMIN_NAME	Nama admin pertama; default Administrator CivicPulse.
MYSQL_HOST	Jika diatur, gunakan MySQL alih-alih SQLite.
MYSQL_PORT	Port MySQL; default 3306.
MYSQL_USER	Pengguna MySQL; default root.
MYSQL_PASSWORD	Kata sandi MySQL.
MYSQL_DATABASE	Database MySQL; default civicpulse_db.
SESSION_COOKIE_SECURE	Kontrol atribut cookie Secure; default aktif di production.
RATELIMIT_STORAGE_URI	Penyimpanan Flask-Limiter; default memory://. Gunakan storage bersama, misalnya Redis, jika deployment memakai beberapa worker.
Jangan menyimpan secret atau kata sandi production di repository. Untuk production, gunakan HTTPS dan secret manager dari platform deployment.

Database dan deployment
SQLite digunakan ketika MYSQL_HOST tidak diatur. Untuk MySQL, atur variabel MYSQL_* di atas. Inisialisasi skema dan admin pertama di production dengan:

flask --app app init-db
Pastikan kredensial database sudah tersedia sebelum menjalankan perintah tersebut. Jika foto harus bertahan setelah restart, gunakan storage persisten untuk static/uploads.

Contoh menjalankan dengan Gunicorn:

python -m pip install gunicorn
gunicorn --bind 0.0.0.0:${PORT:-8000} app:app
Endpoint utama
Method	Path	Keterangan
GET, POST	/	Halaman publik dan pengiriman laporan.
GET	/api/tiket/<ticket_code>	Status dan timeline tiket.
GET, POST	/login	Login administrator.
POST	/logout	Logout administrator.
GET	/admin	Dashboard administrator; perlu login.
GET	/admin/laporan/<id>/foto	Foto laporan; perlu login.
POST	/admin/verifikasi/<id>	Perbarui kategori/status; perlu login.
GET	/admin/export-csv	Ekspor CSV; perlu login.
Endpoint POST dilindungi CSRF. Pengiriman laporan dibatasi lima kali per menit dan login lima kali per 15 menit per alamat klien.

Pemeriksaan terakhir
Pemeriksaan manual pada 1 Desember 2026: halaman publik dan login merespons 200; pelacakan tiket yang ada merespons 200 dan menyamarkan nama pelapor; tiket yang tidak ditemukan merespons 404; dashboard tanpa login diarahkan ke halaman login; dan browser menolak pengiriman formulir kosong. Pemeriksaan ini adalah smoke test, bukan pengganti automated test atau evaluasi kualitas model.

Tes klasifikasi yang disarankan berikutnya mencakup confusion matrix dan precision/recall per kategori pada data Kendari yang telah diverifikasi petugas, terutama pembedaan lampu jalan/PJU dan kerusakan jalan.

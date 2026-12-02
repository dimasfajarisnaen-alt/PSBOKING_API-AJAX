# PLAYZONE — HTML + CSS + JavaScript + PHP, tanpa database

- HTML: halaman tampilan.
- CSS: desain.
- JavaScript: interaksi dan request ke backend.
- PHP: login, registrasi, sesi, booking.
- Penyimpanan: file JSON di folder `data/`, bukan MySQL atau database SQL.

## Menjalankan
1. Ekstrak folder `playzone_html_css_js_php_nodb` ke `C:\xampp\htdocs\`.
2. Jalankan Apache di XAMPP. MySQL tidak perlu dijalankan.
3. Pastikan PHP dapat menulis ke folder `data`.
4. Buka `http://localhost/playzone_html_css_js_php_nodb/`.
5. Daftar akun, login, lalu coba booking.

Jangan membuka HTML dengan klik dua kali (`file://`); gunakan Apache/PHP server agar endpoint dan session berjalan.

Password disimpan dengan `password_hash()`. Data tersimpan pada `data/users.json` dan `data/bookings.json`. Buat cadangan file tersebut. Ini prototipe lokal, bukan sistem produksi.

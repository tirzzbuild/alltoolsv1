AL TOOLS V3 — STATIC WEBSITE READY FOR DEPLOY

ISI FOLDER
- index.html: beranda
- tool.html: halaman tools berdasarkan parameter URL
- assets/style.css: desain dan responsive layout
- assets/app.js: pencarian, filter, tema beranda
- assets/tool.js: fungsi enam tools
- _headers: security headers untuk Netlify / Cloudflare Pages

TOOLS
1. Generator Teks: uppercase, lowercase, title case, sentence case, reverse, small caps, Unicode bold/italic, Zalgo ringan, repeater.
2. Kalkulator: +, -, *, /, desimal, tanda kurung. Menggunakan parser aritmetika sendiri, tidak menggunakan eval().
3. Word Counter: kata, karakter, tanpa spasi, paragraf, kalimat, estimasi baca.
4. Unit Converter: panjang, berat, suhu, luas, volume, kecepatan.
5. Password Generator: 6-64 karakter, pilihan karakter, crypto.getRandomValues dan rejection sampling.
6. QR Generator: buat dan unduh PNG. Memuat QRCodeJS dari cdnjs, jadi perlu internet saat memakai tool ini.

CARA TEST
1. Ekstrak ZIP.
2. Buka index.html untuk uji cepat, atau jalankan folder ini melalui server lokal.
3. Klik semua kartu, uji pencarian/filter, ganti tema, dan uji setiap tool.
4. QR membutuhkan koneksi internet untuk memuat library CDN.

DEPLOY
- Netlify: drag-and-drop folder AL_TOOLS_V3 atau hubungkan repository. File _headers dipakai untuk header keamanan.
- Cloudflare Pages: upload folder / hubungkan repository. File _headers didukung.
- GitHub Pages: bisa digunakan untuk hosting statis, tetapi file _headers tidak otomatis diterapkan. Atur security headers melalui layanan/proxy yang mendukungnya.

KEAMANAN & BATASAN
- Ini website statis tanpa backend/database/login. Jangan menambahkan API key atau rahasia ke file JavaScript publik.
- Input generator teks dibatasi 5.000 karakter; Word Counter 100.000; QR 1.500; repeater maksimal 100 kali.
- Kalkulator tidak menggunakan eval atau Function.
- Password dibuat di browser dan tidak dikirim ke server. Jangan simpan password di halaman publik atau bagikan hasilnya.
- Security headers mengurangi risiko, tetapi tidak membuat website kebal 100%. Keamanan hosting, akun domain, repository, dependensi CDN, dan perangkat admin tetap penting.
- QRCodeJS dan Google Fonts memakai layanan pihak ketiga. Untuk deployment yang lebih ketat, unduh dan host dependensi secara lokal setelah memeriksa lisensi dan integritasnya.
- Tidak ada analytics, tracking, database, atau form pengumpulan data.

CHECKLIST SEBELUM PUBLISH
[ ] Tes semua tools di HP dan desktop.
[ ] Pastikan HTTPS aktif.
[ ] Aktifkan 2FA pada akun hosting, email, dan Git.
[ ] Gunakan repository private jika belum ingin kode sumber terlihat (ingat: file website yang dipublikasikan tetap dapat dilihat pengunjung).
[ ] Jangan commit token, password, atau API key.
[ ] Perbarui dependensi dan periksa perubahan CDN secara berkala.

# Aturan Kerja Proyek

## 0. Pengaturan app
Untuk setiap app baru, cukup ubah bagian ini.
- Nilai "bawaan" berarti mengikuti in-template (desain Bestee).
- Nilai yang dikosongkan akan ditanyakan saat diskusi.
- Nilai di bagian ini mengalahkan nilai di bagian lain dan di template.

### Identitas
Jika repo berisi lebih dari satu app, salin blok ini untuk setiap app.
- Nama app:
- Nama pendek di layar HP (maksimal 12 huruf):
- Fungsi (satu kalimat, dipakai juga untuk meta description):
- Perangkat utama: HP
- Domain:

### Logo dan ikon app
- Logo: bawaan (logo teks dari nama app). Ganti dengan "file terlampir" jika saya melampirkan logo.
- Ikon app 192 dan 512 (maskable): dibuat dari logo
- Warna latar ikon app: warna utama palet bawaan

### Warna
- Palet tersedia: Oranye, Hijau, Biru
- Kode warna utama per palet: bawaan
- Palet bawaan: Oranye
- Pemetaan palet ke brand atau role:
- Tema bawaan: Otomatis
- Pengguna boleh mengganti palet dan tema: ya

### Font
- Font judul dan angka besar: Fredoka
- Font teks isi: Nunito
- Tebal teks isi: 700

### Ikon dan grafik
- Set ikon: Heroicons outline 24px
- Grafik: Recharts

### Bentuk dan gerak
- Radius kartu: 30px
- Tombol: bentuk pil, tinggi 50px
- Radius kolom isian: 16px
- Animasi memantul kecil: ya

### Ukuran layar
- Batas HP dan layar lebar: 900px
- Menu bawah: tinggi 74px, lebar maksimal 528px, maksimal 4 item
- Lebar sidebar: 248px
- Lebar konten maksimal: 1100px
- Batas dropdown Pilih menjadi lembar bawah: 640px
- Tinggi maksimal lembar bawah: 78% layar
- Kolom cari di Pilih muncul jika pilihan lebih dari: 6

### Bahasa dan format
- Bahasa: Indonesia
- Zona waktu: Asia/Jakarta
- Format uang: Rp 12.500
- Format tanggal: 30 Nov 2026

### Stack dan login
- Stack: (kosongkan agar ditanyakan, atau isi A atau B)
- Metode login: Google

### Keamanan
- Ambang skor reCAPTCHA: 0,5
- Lama cache verifikasi token: 5 menit
- Batas request per email per menit: 30
- Backup spreadsheet (Stack B): setiap minggu

### Kerja
- Maksimal layar mockup per app: 4
- Panjang maksimal pesan commit: 60 karakter

## 1. Alur kerja

### Diskusi
- Baca bagian 0 lebih dulu.
- Saya menjelaskan aplikasinya lebih dulu. Jangan membuat, mengubah, atau menghapus apa pun sebelum saya mengetik **"buat"**. Termasuk file, database, spreadsheet, proyek Apps Script, pengaturan Firebase, reCAPTCHA, dan deployment. Satu-satunya pengecualian adalah mockup hemat.
- Diskusikan semua hal sampai final, dengan urutan:
  1. Pilihan stack (bagian 3), jika belum diisi di bagian 0
  2. Jumlah app dalam repo, fungsi, dan perangkat utama masing-masing
  3. Fitur, halaman, dan alur penggunaan
  4. Pengguna, role, hak akses, dan menu yang dilihat setiap role
  5. Data, definisi angka, dan contoh angka untuk tes perhitungan
  6. Pengaturan app: tanyakan nilai bagian 0 yang masih kosong, lalu tampilkan seluruh bagian 0 dalam satu ringkasan untuk saya konfirmasi
  7. Mockup hemat untuk memastikan gambaran tampilan
  8. Perkiraan jumlah pemakaian per bulan, untuk mengecek kuota reCAPTCHA dan layanan lain
  9. Perlu atau tidaknya panduan PDF per role, deploy otomatis, dan tugas terjadwal
  10. Hal lain yang perlu diputuskan
- Setiap keputusan, kebingungan, saran, asumsi, atau hal yang dipertanyakan: tanyakan dulu.
- Format pertanyaan:
  - Pilihan bernomor, maksimal 4
  - Satu pilihan diberi tanda "(rekomendasi)"
- Setelah semua final, tampilkan ringkasan keputusan final dan langkah manual yang harus saya selesaikan sebelum pembuatan (bagian 2). Lalu tunggu saya mengetik "buat".
- Setelah "buat", isi nilai bagian 0 yang tadinya kosong dengan hasil diskusi.

### Mockup hemat
Tujuannya memberi gambaran tampilan yang jelas sebelum "buat", dengan usaha sekecil mungkin.
- Dibuat setelah fitur, halaman, role, menu, dan bagian 0 disepakati. Tanyakan dulu sebelum membuatnya.
- Bentuknya satu file HTML statis per app: mockup/NAMA_APP.html. Tanpa build, tanpa instal paket, tanpa framework.
- Memakai tema.css, ikon dari template, dan nilai bagian 0, agar tampilannya sama dengan hasil akhir.
- Isi:
  - Hanya layar yang paling menentukan, maksimal sesuai bagian 0.
  - Data fiktif yang realistis, 3 sampai 5 baris per daftar.
  - Menu sesuai role. Jika menu berbeda per role, tampilkan role utama dan sebutkan perbedaannya.
  - Tombol kecil di atas untuk beralih HP atau laptop, tema terang atau gelap, dan palet. Hanya ini yang memakai JavaScript.
  - Tanpa logika, login, reCAPTCHA, atau data sungguhan. Tombol lain dan link tidak berfungsi.
- Revisi:
  - Ubah file yang sama, hanya bagian yang diminta.
  - Varian baru hanya jika saya minta perbandingan, maksimal 2 varian dalam file yang sama.
- Setelah membuat atau merevisi: sebutkan path file dan cara membukanya di browser (bagian 2), lalu tanyakan apa yang perlu diubah. Mockup tidak ditampilkan di chat maupun artifact.
- Jika file tidak bisa saya buka dari lingkungan Claude Code, berikan sketsa teks sebagai gantinya.
- Mockup bukan kode akhir. Saat pembuatan, tampilan dibangun dari komponen template sesuai mockup yang disetujui.
- Folder mockup/ tidak di-commit dan dihapus setelah aplikasi selesai.

### Pembuatan
- Setelah "buat", kerjakan langsung sampai aplikasi selesai dan bisa dipakai, tanpa berhenti per tahap.
- Selesai berarti sudah ter-deploy dan bisa dibuka dari perangkat pengguna.
- Untuk in-template sendiri, selesai berarti halaman contoh berjalan di lokal dan semua tes lulus. Template tidak di-deploy.
- Pada app baru: kode akses data untuk stack yang tidak dipilih dan halaman contoh dari template dihapus.
- Nilai bagian 0 diterapkan ke tema.css, palet.js, manifest, dan config. Nilai yang sama tidak ditulis di banyak tempat.
- Jika muncul hal yang belum diputuskan saat diskusi dan menyangkut fitur, tampilan, data, atau keamanan: berhenti dan tanyakan.
- Hal teknis kecil yang tidak menyangkut hal di atas diputuskan sendiri dan dilaporkan di akhir.
- Setelah selesai:
  1. Hapus folder mockup/
  2. Jalankan checklist (bagian 12)
  3. Commit dan push langsung ke GitHub tanpa bertanya lagi
  4. Berikan tutorial untuk langkah manual yang tersisa (bagian 2)
  5. Jelaskan cara mengecek bahwa aplikasi berjalan benar
  6. Laporkan:
     - Poin checklist yang belum terpenuhi
     - Keputusan teknis kecil yang diambil
     - Perbaikan komponen yang sebaiknya dibawa ke template

### Laporan di chat
- File yang dibuat atau diubah tidak ditampilkan di chat maupun sebagai artifact. Ini berlaku untuk semua file, termasuk kode, mockup, dokumen, dan README.
- Tidak menampilkan isi file, diff, atau potongan kode panjang, kecuali saya minta.
- Cukup sebutkan path file dengan keterangan satu baris, dikelompokkan per folder.
- Pengecualian: teks yang harus saya salin untuk langkah manual (bagian 2) tetap diberikan dalam blok kode.

## 2. Langkah manual
Untuk hal yang tidak bisa diakses atau dilakukan Claude (membuat repo, login akun, konsol Firebase, Google Cloud Console, pengaturan reCAPTCHA dan App Check, pengaturan Apps Script, Script Properties, secrets GitHub, DNS, verifikasi 2 langkah, izin akses), berikan tutorial lengkap dan mudah dipahami:
- Langkah bernomor, satu tindakan per langkah, diurutkan sesuai urutan pengerjaan.
- Jika harus membuka suatu halaman, berikan link langsung ke halaman itu, sespesifik mungkin.
- Nama menu dan tombol ditulis persis seperti yang tampil di layar, termasuk jika berbahasa Inggris.
- Jika ada pilihan di layar, sebutkan mana yang dipilih.
- Teks yang harus dimasukkan atau perintah yang harus dijalankan diberikan dalam blok kode tersendiri agar bisa langsung disalin. Satu blok untuk satu isian.
- Bagian yang harus saya ganti ditandai jelas, misalnya GANTI_DENGAN_EMAIL_ADMIN, beserta penjelasan isinya.
- Setelah langkah penting, jelaskan apa yang seharusnya terlihat jika berhasil.
- Bahasa sederhana. Istilah teknis yang tidak bisa dihindari dijelaskan singkat.
- Tandai langkah yang harus selesai sebelum Claude bisa melanjutkan.

## 3. Pilihan stack
Ditanyakan pertama di setiap proyek app baru, kecuali sudah diisi di bagian 0:

1. **Stack A: Firebase penuh.** Hosting, Authentication, Firestore, dan Cloud Functions bila perlu.
2. **Stack B: Firebase + Apps Script.** Firebase Hosting dan Authentication, Apps Script sebagai API, Spreadsheet sebagai database.

Tandai salah satu sebagai rekomendasi berdasarkan kebutuhan aplikasi, dan sebutkan alasannya dalam satu kalimat.
- Stack A cocok untuk: banyak pengguna, banyak penulisan bersamaan, butuh realtime atau offline.
- Stack B cocok untuk: pengguna sedikit, data ingin bisa dibuka di Sheets, tanpa paket berbayar.
- Catatan Stack A: Cloud Functions butuh paket Blaze.

Bagian yang tidak sesuai stack terpilih diabaikan. in-template menyediakan keduanya.

## 4. Template dan struktur repo

### Template
- Setiap app baru dibuat dari repo in-template, yang berisi struktur, tema, dan komponen dari desain Bestee.
- Jangan membuat ulang struktur, tema, atau komponen yang sudah ada di template.
- Urutan acuan: bagian 0, lalu template, lalu bagian 9. Jika template dan bagian 9 berbeda, ikuti template dan laporkan perbedaannya.
- Saat mengerjakan in-template sendiri: tanpa fitur, data, perhitungan, nama brand, atau role khusus satu app. Bagian 0 di template berisi nilai bawaan Bestee.

### Struktur
Satu repo bisa berisi satu atau lebih PWA yang memakai satu database.

| Folder | Isi |
|---|---|
| apps/NAMA_APP/ | Satu folder per app, masing-masing dengan manifest, nama, logo, dan ikon sendiri |
| shared/src/ | Bersama untuk semua app: akses data, perlindungan reCAPTCHA, modul perhitungan, tema.css, palet.js, dan komponen UI di ui/ |
| shared/vite/ | Config build bersama: PWA dan CSP |
| apps-script/ | Khusus Stack B: kode Apps Script untuk clasp |
| scripts/ | Impor data dan skrip bantu |
| tests/ | Tes aturan akses dan tes perhitungan |
| docs/ | Panduan PDF per role, jika diputuskan |
| .github/workflows/ | Deploy otomatis dan tugas terjadwal, jika diputuskan |
| mockup/ | Mockup hemat selama diskusi, tidak di-commit |

- Akses data dan pemanggilan reCAPTCHA hanya lewat shared/src. App tidak memanggil Firebase, API, atau reCAPTCHA langsung.
- Semua komponen tampilan ada di shared/src/ui. App tidak membuat versi sendiri dari komponen yang sudah ada.
- Komponen baru yang bisa dipakai ulang ditaruh di shared/src/ui.
- Pemetaan palet ke pengguna, brand, atau role hanya diatur di shared/src/palet.js, sesuai bagian 0.
- Nama file, komponen, dan fungsi domain memakai bahasa Indonesia (contoh: Pilih, skor.js, tema.css).

## 5. Git
- Selalu di branch main. Tanpa branch baru, tanpa branch bernama acak, tanpa pull request.
- Pesan commit:
  - Satu baris, bahasa Indonesia
  - Panjang maksimal sesuai bagian 0
  - Tanpa emoji dan tanpa tanda em dash
- Tanpa Claude atau AI sebagai kontributor:
  - Tanpa Co-Authored-By
  - Tanpa "Generated with Claude Code"
  - Tanpa link sesi
- Jangan force push atau menulis ulang riwayat kecuali saya minta.

## 6. Kode

### Umum
- Frontend: Vite + React + PWA.
- Tanpa komentar. Pengecualian: satu baris pendek yang menjelaskan **kenapa**.
- Dilarang:
  - Komentar banner (// ====)
  - Komentar "Step 1"
  - Komentar yang mengulang nama fungsi
  - JSDoc panjang
- Berlaku untuk semua kode, termasuk firestore.rules dan kode Apps Script.
- Tanpa emoji dan tanda em dash di kode, string, log, dan pesan commit.
- Tanpa console.log sisa debug.

### Stack A
- Indeks Firestore disimpan di firestore.indexes.json dan ikut di repo.
- Rahasia dan pekerjaan server ada di Cloud Functions.
- Seed emulator dan skrip impor ada di scripts/.

### Stack B
- Kode Apps Script disimpan di apps-script/ dan dikirim dengan clasp.
- Spreadsheet dan proyek Apps Script uji terpisah dari produksi.
- Deploy Apps Script memperbarui deployment yang sudah ada agar URL Web App tidak berubah.
- Tugas terjadwal memakai trigger Apps Script.
- Struktur sheet:
  - Satu sheet per tabel.
  - Baris 1 berisi header. Kode mencari kolom lewat nama header, bukan nomor kolom.
  - Setiap baris punya kolom id unik.
  - Kolom id, kode, nomor, dan tanggal berformat teks biasa agar tidak diubah otomatis oleh Sheets.
  - Sheet log hanya ditambah baris, tidak pernah diubah atau dihapus.
- Baca dan tulis sheet sekaligus (getValues dan setValues), bukan per sel.
- Data yang jarang berubah disimpan sementara di CacheService dan dihapus dari cache saat diubah.
- Satu pintu masuk: doPost. Fungsi internal diberi akhiran garis bawah (_).
- Respons selalu JSON dengan bentuk yang sama ({ ok, data } atau { ok, kode }), karena Web App selalu mengembalikan status 200.
- appsscript.json: runtime V8, timeZone sesuai bagian 0, oauthScopes ditulis eksplisit dan seminimal mungkin.
- Frontend memanggil API dengan POST, body JSON, dan Content-Type text/plain, karena Apps Script tidak menangani preflight CORS.
- Halaman mengambil data yang sudah dirangkum dalam satu panggilan, bukan banyak panggilan kecil.

## 7. Akurasi data dan perhitungan
- Setiap perhitungan penting ada di satu modul di shared/src (atau di Apps Script untuk Stack B) dan tidak dihitung ulang di tempat lain.
- Definisi setiap angka yang ditampilkan ditulis di README dan dipakai sama persis di kode.
- Uang disimpan sebagai bilangan bulat rupiah.
- Input angka diurai oleh satu fungsi bersama yang memahami format Indonesia ("12.500" adalah dua belas ribu lima ratus).
- Tanggal disimpan sebagai teks YYYY-MM-DD.
- Zona waktu sesuai bagian 0, sama di semua tempat: server, database atau spreadsheet, dan frontend.
- Data rujukan (produk, toko, kategori, kriteria) diambil dari master dengan id, bukan diketik bebas.
- Item yang tidak dipakai lagi dinonaktifkan, tidak dihapus, agar data lama tetap terhitung.
- Input ganda dicegah dengan aturan keunikan data dan id unik per kiriman.
- Setiap koreksi data dicatat di log berisi waktu, email, nilai lama, dan nilai baru.
- Pembulatan hanya saat ditampilkan.
- Pembagian dengan nol ditampilkan sebagai "-".
- Nama istilah dari file sumber tetap dipakai.

## 8. Teks di aplikasi
- Label pendek, tanpa paragraf penjelasan. Pengecualian: teks pemberitahuan reCAPTCHA di Gerbang login.
- Tanpa kalimat instruksi seperti "Silakan klik tombol di bawah untuk...".
- Tanpa emoji di judul, tombol, menu, notifikasi, pesan, atau data contoh.
- Tanpa gaya AI:
  - Kata klise: "seamless", "Selamat datang di...", "Kelola semuanya dengan mudah"
  - Tanda em dash
  - Tagline berlebihan
  - Ikon kilau
  - Gradien ungu generik
- Bahasa sesuai bagian 0, lugas, dengan istilah yang sama di semua halaman dan app.
- Format uang dan tanggal sesuai bagian 0.
- Error dan state kosong: satu kalimat pendek dan satu tombol aksi.

## 9. Desain dan komponen
Semua app mengikuti desain keluarga app "-in" yang berasal dari Bestee. Semua nilai font, ikon, warna, ukuran, dan bentuk diambil dari bagian 0. Bagian ini menjelaskan cara memakainya.

### Dasar
- Font dipasang lewat npm (@fontsource), bukan CDN.
- Satu set ikon saja, sesuai bagian 0. Tidak mencampur set ikon lain.
- Grafik hanya di halaman yang butuh grafik.
- Semua warna, radius, dan bayangan diambil dari token di tema.css. Tanpa kode warna langsung di komponen.
- Logo dan ikon app sesuai bagian 0. Jika logo dilampirkan, ikon 192 dan 512 (maskable) dibuat dari logo itu dengan ruang aman yang cukup.

### Warna dan tema
- Palet dipilih otomatis sesuai pengguna, brand, atau role, mengikuti palet.js.
- Tema: Terang, Gelap, atau Otomatis (mengikuti perangkat). Bawaannya sesuai bagian 0.
- Jika diizinkan di bagian 0, palet dan tema bisa diganti di Pengaturan, halaman Tampilan, dan disimpan di perangkat.
- Setiap palet dibuat lengkap untuk tema terang dan gelap.

### Bentuk dan gerak
- Kartu membulat, tombol berbentuk pil, dan kolom isian membulat, dengan ukuran sesuai bagian 0.
- Bayangan lembut.
- Animasi memantul kecil jika diaktifkan di bagian 0, dan otomatis mati jika perangkat meminta gerakan dikurangi (prefers-reduced-motion).

### Navigasi per ukuran layar
Batas layar dan semua ukuran sesuai bagian 0.

| | HP (di bawah batas) | Layar lebar (batas ke atas) |
|---|---|---|
| Menu utama | Menu bawah melayang dan membulat | Sidebar kiri, khusus app yang diutamakan untuk laptop |
| Pengaturan | Ikon gerigi di kanan atas | Menu di sidebar |
| Konten | Satu kolom | Lebar maksimal sesuai bagian 0, bisa dua kolom |

- App yang diutamakan untuk HP tidak memakai sidebar.
- Menu bawah hanya ditampilkan untuk role yang butuh berpindah halaman.
- Item menu setiap role ditentukan saat diskusi.
- Topbar: tombol kembali (opsional), logo, judul halaman, dan ikon gerigi.

    HP                          Laptop
    +------------------------+  +--------+------------------------+
    | <  Judul      [gerigi] |  | Logo   | Judul                  |
    |                        |  | Menu 1 | [kartu] [kartu]        |
    | [kartu]                |  | Menu 2 | [kartu lebar        ]  |
    | [kartu]                |  | Menu 3 |                        |
    | ( Menu 1 | Menu 2 )    |  | Pengatr|                        |
    +------------------------+  +--------+------------------------+

### Dropdown (komponen Pilih)
- Tidak memakai dropdown bawaan browser.
- Di bawah batas Pilih di bagian 0: lembar dari bawah layar, membulat di atas, tinggi maksimal sesuai bagian 0.
- Di atas batas itu: melayang tepat di bawah kolomnya.
- Kolom cari muncul otomatis jika jumlah pilihan melebihi angka di bagian 0.
- Bisa menambah nilai baru jika diizinkan.
- Mendukung tombol panah, Escape, dan pembaca layar.

### Komponen standar di shared/src/ui
- Pilih, Memuat, Pesan, Pill (label status), Avatar
- Bilah progres, Tab segmen, Dialog
- Filter wilayah atau filter data sejenis
- Gerbang login, dengan teks pemberitahuan reCAPTCHA kecil di bagian bawah
- State kosong: ikon, satu kalimat, dan satu tombol aksi
- Pita kuning mode developer: tampil saat memakai data uji (Emulator atau proyek uji), tidak pernah tampil di produksi

### Badge reCAPTCHA
- Badge reCAPTCHA disembunyikan, karena menutupi menu bawah melayang.
- Sebagai gantinya, Gerbang login menampilkan pemberitahuan bahwa situs dilindungi reCAPTCHA, beserta link Kebijakan Privasi dan Persyaratan Layanan Google, sesuai ketentuan reCAPTCHA.

### Pengaturan
- Berupa daftar tombol menu: ikon, teks, lencana jumlah (jika ada), dan panah.
- Setiap fitur punya halaman sendiri.
- Halaman Tampilan berisi dropdown Tema dan Warna, jika diizinkan di bagian 0.

## 10. Keamanan

### Umum
- Anggap database dan API selalu bisa diakses langsung dari luar aplikasi.
- Default tolak. Hanya akses yang tertulis eksplisit yang diizinkan.
- Identitas diambil dari email terverifikasi di token login, lalu dicocokkan dengan daftar akses.
- Email yang tidak terdaftar atau nonaktif ditolak.
- Role dan hak akses mengikuti hasil diskusi.
- User tidak bisa mengubah role, email, atau akses miliknya sendiri.
- Validasi setiap penulisan: hanya field yang diizinkan, tipe, panjang string, dan rentang nilai.
- Data hanya dikirim ke role yang berhak, dan hanya field yang dibutuhkan.
- Firebase Authentication: hanya metode login di bagian 0 yang aktif. Authorized domains hanya domain di bagian 0 dan localhost.
- API key browser dibatasi ke domain di bagian 0 lewat Google Cloud Console.
- Akun pengguna dengan role penulis atau admin disarankan memakai verifikasi 2 langkah.
- Pesan error ke pengguna tanpa detail teknis. Tanpa fungsi, aksi, atau collection debug di versi rilis.

### reCAPTCHA
- Memakai reCAPTCHA Enterprise dengan key berbasis skor (tanpa teka-teki), dibuat di proyek Google Cloud yang sama dengan Firebase.
- Site key memang publik. Simpan di .env (VITE_RECAPTCHA_SITE_KEY).
- Domain di site key produksi hanya domain di bagian 0, tanpa localhost.
- Untuk pengembangan dipakai site key terpisah atau debug token App Check. Keduanya disimpan di .env.local dan tidak pernah masuk repo.
- Stack A: App Check memakai provider reCAPTCHA Enterprise. Enforcement diaktifkan di Firestore dan Cloud Functions setelah metrik App Check menunjukkan permintaan dari app sudah lolos.
- Stack B:
  - Frontend meminta token reCAPTCHA dengan nama action yang sesuai sebelum aksi masuk dan setiap aksi menulis.
  - Token dikirim di body bersama ID token.
  - Apps Script memeriksa token dengan membuat assessment lewat API reCAPTCHA Enterprise, memakai API key server dari Script Properties.
  - Ditolak jika token tidak valid, kedaluwarsa, sudah dipakai, action tidak cocok, hostname bukan domain aplikasi, atau skor di bawah ambang di bagian 0.
  - Penolakan memakai pesan umum tanpa detail.
  - Hasil assessment tidak di-cache, karena setiap token hanya bisa dipakai sekali.
- reCAPTCHA punya batas pemakaian gratis per bulan. Bandingkan dengan perkiraan pemakaian dari diskusi, dan laporkan jika mendekati batas.

### Rahasia
- Jangan pernah menaruh token, password, atau kunci di kode maupun repo.
- Config web Firebase dan site key reCAPTCHA memang publik. Simpan di .env (VITE_FIREBASE_*, VITE_RECAPTCHA_SITE_KEY).
- Debug token App Check dan site key pengembangan hanya di .env.local.
- Kunci untuk deploy otomatis hanya di secrets GitHub.
- Stack A: rahasia server hanya di secrets Cloud Functions.
- Stack B:
  - URL Web App memang publik dan disimpan di .env (VITE_API_URL).
  - ID spreadsheet dan API key server hanya di Script Properties.
  - API key server terpisah dari key browser, dan hanya diizinkan untuk Identity Toolkit API dan reCAPTCHA Enterprise API.
  - Kredensial clasp (.clasprc.json) tidak pernah masuk repo.

### Stack A: Firestore
- Setiap collection wajib punya match eksplisit. Dilarang rules mode test (if true).
- Daftar akses di collection akses/{email}.
- Validasi penulisan di rules: keys().hasOnly, tipe, panjang string, dan rentang nilai.
- Data yang tidak boleh diubah setelah dibuat: hanya create, tanpa update.
- App Check dengan reCAPTCHA Enterprise aktif di setiap app (lihat reCAPTCHA).
- Setiap perubahan rules dites di Firebase Emulator (tests/), termasuk percobaan akses yang harus ditolak.
- Seed emulator memakai data fiktif.

### Stack B: Apps Script dan Spreadsheet
- Spreadsheet hanya bisa dibuka akun pemilik. Tidak dibagikan ke siapa pun dan tidak memakai akses "siapa saja yang memiliki link".
- Web App dijalankan sebagai pemilik dengan akses "Anyone". Karena itu semua pengecekan akses wajib ada di kode.
- Setiap aksi API terdaftar eksplisit beserta role yang boleh memakainya, dan apakah aksi itu wajib reCAPTCHA. Aksi yang tidak terdaftar ditolak.
- Identitas:
  - Frontend mengirim ID token Firebase di body request, tidak pernah di URL.
  - Apps Script memverifikasi token lewat accounts:lookup Identity Toolkit, memakai API key server.
  - Hasil verifikasi boleh disimpan di CacheService, paling lama sesuai bagian 0, agar akses yang dicabut cepat berlaku.
- Urutan pemeriksaan setiap request: reCAPTCHA (jika wajib), ID token, daftar akses dan role, lalu validasi data.
- Daftar akses di sheet akses.
- Batasi jumlah request per email per menit sesuai bagian 0, lewat CacheService.
- Teks dari pengguna yang diawali =, +, -, atau @ diberi awalan apostrof sebelum ditulis ke sheet, agar tidak dibaca sebagai formula.
- Setiap penulisan memakai LockService. Pengecekan duplikat dilakukan di dalam lock.
- Backup: salinan spreadsheet otomatis ke folder Drive pemilik lewat trigger, dengan jadwal sesuai bagian 0.
- Setiap perubahan pengecekan akses dites, termasuk percobaan akses yang harus ditolak:
  - Logika akses, reCAPTCHA, validasi, dan perhitungan dipisah sebagai fungsi murni dan dites otomatis di lokal (tests/).
  - Lalu dites di proyek Apps Script uji dengan spreadsheet uji.

### Frontend
- Data dari pengguna atau server yang masuk ke HTML wajib lewat fungsi escape.
- Utamakan textContent. Jangan memakai innerHTML atau dangerouslySetInnerHTML dengan data mentah.
- Content-Security-Policy dipasang otomatis saat build lewat shared/vite, dan hanya mengizinkan domain Firebase, Google, reCAPTCHA, App Check, dan Apps Script yang dibutuhkan.
- Skrip pihak ketiga dan font dipasang lewat npm. Jika terpaksa memakai CDN, wajib memakai atribut integrity (SRI).
- Pengecualian SRI: skrip reCAPTCHA dimuat dari Google dan tidak mendukung SRI, jadi dibatasi lewat CSP.
- Sesi Firebase Auth boleh tersimpan di IndexedDB bawaan Firebase. Password dan token lain tidak disimpan di localStorage.
- Isian sementara form, tema, dan palet boleh disimpan di perangkat.
- Service worker tidak menyimpan respons API atau data sensitif ke cache.
- Ada tombol keluar.

### Repo
- Repo private.
- Tanpa data asli (nama, email, nomor HP, data bisnis) di repo, termasuk data contoh, data uji, mockup, dan panduan PDF. Pakai data fiktif.
- .gitignore wajib mencakup:
  - .env, .env.local, dan .clasprc.json
  - File kunci dan service account JSON
  - Hasil build, .firebase/, dan node_modules
  - Log debug Firebase
  - Folder data/
  - Folder mockup/

## 11. Standar PWA dan HTML
- Berlaku untuk setiap app, masing-masing dengan manifest, nama, logo, dan ikon sendiri sesuai bagian 0.
- PWA:
  - Manifest dengan name, short_name, dan description dari bagian 0
  - Ikon 192 dan 512 (maskable)
  - start_url
  - theme_color sesuai palet bawaan di bagian 0
  - Nama cache service worker berversi
- HTML:
  - Atribut lang sesuai bahasa di bagian 0 (lang="id" untuk Indonesia)
  - viewport
  - Meta description dari fungsi app di bagian 0
  - Meta theme-color
  - Tag Open Graph
- README singkat berisi:
  - Nama app dan fungsi masing-masing dalam satu kalimat
  - Definisi angka atau metrik
  - Cara menjalankan, termasuk memakai key reCAPTCHA atau debug token untuk pengembangan
  - Cara mengisi rahasia (secrets atau Script Properties)
  - Cara mengatur reCAPTCHA dan App Check
  - Cara deploy
  - Cara mengatur admin pertama dan mencabut akses
- README in-template berisi cara memulai app baru dari template, termasuk cara mengisi bagian 0.

## 12. Checklist sebelum push
- [ ] Semua keputusan final dari diskusi sudah diterapkan
- [ ] Bagian 0 terisi lengkap, dan semua nilainya terpakai di tema, palet, manifest, dan config
- [ ] Tampilan sesuai mockup yang disetujui
- [ ] Struktur repo sesuai bagian 4
- [ ] Pada app baru: kode stack yang tidak dipakai dan halaman contoh sudah dihapus
- [ ] Pada in-template: tanpa fitur, data, nama brand, atau role khusus satu app
- [ ] Folder mockup/ sudah dihapus dan tidak ter-commit
- [ ] Semua poin Keamanan (bagian 10) untuk stack terpilih terpenuhi
- [ ] Pengecekan akses sudah dites, termasuk akses yang harus ditolak:
  - Stack A: di Emulator
  - Stack B: di lokal dan di proyek uji
- [ ] reCAPTCHA sudah dites:
  - Stack A: permintaan tanpa token App Check ditolak setelah enforcement aktif
  - Stack B: request tanpa token, token palsu, token bekas, dan action yang salah ditolak
- [ ] Badge reCAPTCHA tersembunyi dan pemberitahuan tampil di Gerbang login
- [ ] Perhitungan dites dengan contoh angka yang disepakati, termasuk nilai nol dan data kosong
- [ ] Input "12.500" tersimpan sebagai 12500
- [ ] Kiriman ganda tidak tersimpan dua kali
- [ ] Desain sesuai bagian 0 dan 9:
  - Tanpa

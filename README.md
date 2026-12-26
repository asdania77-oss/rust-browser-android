# Rust Browser Android

Browser Android ringan dan cepat oleh **Duha / Scooby Doo**, dengan inti
pemblokir iklan Rust asli supaya halaman dan video berjalan lancar tanpa
iklan yang mengganggu.

## Fitur utama

- Pemblokir iklan dan pelacak (inti Rust), YouTube dan situs lain tampil
  mobile-first pas selebar layar HP.
- Navigation bar Mode Komplit / Mode Simpel + tombol panah sembunyi/tampil,
  status bar Android (baterai, sinyal, jam) selalu terlihat.
- Pintasan halaman utama bisa ditambah manual, pengalih tab ber-preview,
  tarik ke bawah untuk refresh.
- Pencarian suara bahasa Indonesia dan pencarian gambar.
- Histori bisa dihapus semua, berkas unduhan bisa dihapus beneran dari HP.
- Banyak widget layar utama: pencarian, suara, gambar, pintasan situs,
  perisai, bookmark, unduhan, riwayat, cek update, dan widget besar.
- Mode Baca Bersih, Unduh Media (resume), Penerjemah Halaman,
  Screenshot halaman penuh + PDF, Kunci Aplikasi sidik jari/PIN.
- Sinkron Bookmark & Tab lokal (file + kode), Penghemat Data,
  Anti-Popup & Anti-Redirect, Toko Ekstensi internal.
- Bisa dijadikan browser default Android dari Pengaturan aplikasi.

## Cara install

1. Buka halaman **Releases** repo ini.
2. Download berkas `RustBrowser-Android-*.apk` versi terbaru.
3. Pasang APK-nya di HP Android (izinkan install dari sumber ini bila
   diminta). Versi baru bisa dipasang menimpa versi lama, data tetap.

## Update otomatis

Setiap aplikasi dibuka, Rust Browser otomatis mengecek rilis terbaru di
repo ini. Bila ada versi lebih baru, popup **Download & Install** muncul
di dalam aplikasi; bila sudah versi terbaru, tidak ada popup. Cek manual
juga tersedia di Pengaturan → Cek update.

Versi terbaru: **0.3.0** — semua fitur baru: Mode Baca Bersih, Unduh
Media bisa dilanjutkan (resume), Anti-Popup & Anti-Redirect,
Penerjemah Halaman, Screenshot Halaman Penuh + PDF, Kunci Aplikasi
sidik jari/PIN, Sinkron Bookmark & Tab lokal (file + kode),
Penghemat Data, Mini Player & Putar Latar, dan Toko Ekstensi
internal. Adblock YouTube diperkuat v0.2.9 tetap dipertahankan
dengan jalur pemutar aman supaya video tidak hitam.

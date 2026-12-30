<p align="center"><img src="gambar/logo.svg" width="112" alt="Logo Gumam: huruf G yang sedang bernyanyi"></p>

<h1 align="center">Gumam</h1>

<p align="center">Lirik melayang untuk Windows, Mac, dan Android, supaya bisa ikut bernyanyi sambil bekerja atau ngoding.</p>

<p align="center"><a href="https://github.com/demsdivo11/gumam/releases/latest"><b>Unduh untuk Windows</b></a> · <a href="https://github.com/demsdivo11/gumam/releases/tag/mac-v0.2.1"><b>Unduh untuk Mac (versi uji)</b></a> · <a href="https://github.com/demsdivo11/gumam/releases/tag/android-v0.1.1"><b>Unduh untuk Android (versi uji)</b></a></p>

![Gumam mode kartu dengan latar kaca di atas editor kode](gambar/kartu.png)

Gumam mengikuti lagu yang sedang diputar di aplikasi Spotify atau pemutar lain, lalu menampilkan liriknya di atas jendela apa pun. Gratis, tanpa akun, dan tanpa login.

## Pasang di Windows

1. Unduh ZIP dari [halaman rilis](https://github.com/demsdivo11/gumam/releases/latest), lalu ekstrak ke folder mana saja.
2. Buka `Gumam.exe`, lalu putar lagu di aplikasi Spotify. Untuk pemutar lain, ubah "Baca lagu dari" di pengaturan.

Windows mungkin menampilkan peringatan SmartScreen karena aplikasinya belum punya tanda tangan digital. Kalau Anda percaya sumbernya, pilih **More info > Run anyway**. Kode SHA-256 tiap unduhan ada di catatan rilisnya.

Butuh Windows 10 versi 2004 ke atas, 64-bit. Sejauh ini baru diuji di Windows 10 22H2.

## Pasang di Mac (versi uji)

1. Buka [rilis Mac](https://github.com/demsdivo11/gumam/releases/tag/mac-v0.2.1), lalu unduh ZIP **Apple-Silicon** untuk chip M1 ke atas, atau **Intel** untuk Mac lama. Cek jenisnya di menu Apple > About This Mac.
2. Ekstrak, seret **Gumam** ke folder Applications, lalu buka.
3. macOS akan menahannya karena Gumam belum terdaftar di Apple. Klik **Done**, buka **System Settings > Privacy & Security**, lalu klik **Open Anyway**. Cukup sekali.
4. Putar lagu di aplikasi Spotify, lalu pilih **OK / Allow** saat macOS bertanya apakah Gumam boleh mengontrol Spotify.

Butuh macOS 13 ke atas. Memperbarui dari versi lama: keluar dari Gumam, lalu timpa yang ada di Applications. Izin di langkah 3 dan 4 mungkin diminta lagi.

## Pasang di Android (versi uji)

1. Buka [rilis Android](https://github.com/demsdivo11/gumam/releases/tag/android-v0.1.1) dari HP, unduh file **APK**, lalu buka. Izinkan pemasangan dari browser kalau diminta.
2. Android bisa menampilkan peringatan atau meminta verifikasi tambahan, termasuk menunggu satu hari, karena pembuatnya belum terdaftar di Google. Ikuti langkah di layar kalau Anda percaya sumbernya.
3. Buka Gumam, lalu beri izin yang diminta: **tampil di atas aplikasi lain** dan **akses notifikasi**. Kalau muncul "Setelan dibatasi", buka Info aplikasi Gumam, ketuk titik tiga di kanan atas, lalu izinkan setelan yang dibatasi.
4. Di HP Xiaomi, Redmi, dan Poco, nyalakan juga **Mulai otomatis**. Tanpa itu, liriknya tidak muncul lagi setelah HP dimulai ulang.
5. Putar lagu.

Butuh Android 10 ke atas. Kaca buram butuh Android 12 dan HP yang mendukungnya. Sejauh ini baru diuji di Redmi 12C (Android 14) dengan aplikasi Spotify.

![Gumam di Android: mode kartu, pil, dan album](gambar/android.png)

## Fitur

Berlaku untuk semua versi. Bedanya ada di bawah: [Mac](#beda-versi-mac) dan [Android](#beda-versi-android).

- **Empat mode:** Kartu, Pil (satu baris), Teks (lirik saja), dan Album (sampul besar)
- **Latar kaca** yang warna dan kepekatannya bisa diatur, atau latar dari sampul, polos, dan tanpa latar
- **Lirik sinkron** yang bisa diklik untuk lompat ke baris itu, dengan geser waktu per lagu
- **Huruf Latin** untuk lirik Korea, Mandarin, Jepang, dan lainnya, tanpa internet
- **Isi warna ala karaoke,** pilihan huruf, dan warna aksen dari sampul
- **Gambar lirik** untuk story atau status, disalin atau disimpan sebagai PNG
- **Kontrol pemutar:** putar, lompat, acak, ulangi, dan volume khusus aplikasi musiknya
- **Tembus klik:** mouse melewati widget, dan widget memudar supaya yang di baliknya terbaca
- **Menghilang saat iklan** di aplikasi Spotify, lalu muncul lagi begitu lagu berikutnya mulai. Gumam tidak memblokir iklan: iklannya tetap berputar, hanya widgetnya yang sembunyi

| Pil | Album |
| --- | --- |
| ![Mode pil, satu baris lirik](gambar/pil.png) | ![Mode album dengan sampul besar](gambar/album.png) |

| Latar dari sampul | Pengaturan |
| --- | --- |
| ![Mode kartu dengan latar dari sampul album](gambar/sampul.png) | ![Jendela pengaturan Gumam](gambar/pengaturan.png) |

Lagu, lirik, dan sampul di gambar ini hanya contoh.

### Beda versi Mac

- Hanya membaca aplikasi Spotify. macOS tidak mengizinkan aplikasi lain membaca lagu dari semua pemutar.
- Gelombang di mode Pil berupa animasi, tidak mengikuti suara. Untuk itu macOS meminta izin merekam audio.
- Kaca memakai tiga bahan bawaan macOS (Buram, Jernih, Lembut) dan sudutnya tetap. Di latar lain, sudutnya bisa diatur.

### Beda versi Android

- Tidak ada volume, acak, dan ulangi.
- Gelombang di mode Pil berupa animasi, tidak mengikuti suara.
- Lirik Jepang yang memakai kanji tetap tampil aslinya.
- Tidak ada pintasan keyboard. Sebagai gantinya ada ubin Gumam di panel pengaturan cepat.

## Cara pakai

Di Windows dan Mac:

| Aksi | Windows | Mac |
| --- | --- | --- |
| Pindah | Seret widget ke mana saja | Sama |
| Kunci / buka posisi | Klik ikon gembok (muncul saat mouse di atas widget) | Sama |
| Ubah ukuran | Seret sudut kanan bawah | Sama |
| Ganti kartu / pil | Klik dua kali | Sama |
| Mode album | Klik sampul di kartu | Sama |
| Lompat ke satu baris | Klik baris liriknya | Sama |
| Menu | Klik kanan widget atau ikon tray | Klik kanan widget atau ikon G di bilah menu |
| Tampil / sembunyi | `Ctrl+Alt+Shift+L` | `Control+Option+Command+L` |
| Tembus klik | `Ctrl+Alt+Shift+K` | `Control+Option+Command+K` |
| Ganti mode | `Ctrl+Alt+Shift+M` | `Control+Option+Command+M` |

Di Android:

| Aksi | Caranya |
| --- | --- |
| Munculkan tombol | Ketuk widget |
| Pindah | Seret widget |
| Ganti kartu / pil | Ketuk dua kali |
| Mode album | Ketuk sampul di kartu |
| Ubah ukuran | Seret sudut kanan bawah saat tombol terlihat |
| Lompat ke satu baris | Ketuk baris liriknya saat tombol terlihat |
| Tampil / sembunyi | Ubin Gumam di panel pengaturan cepat |

## Privasi

- Judul, artis, album, dan durasi lagu dikirim ke [lrclib.net](https://lrclib.net) untuk mencari lirik. Tidak ada data lain yang dikirim.
- Di Windows, gelombang di mode Pil dihitung di memori dari suara yang keluar dari PC. Tidak direkam, dan bisa dimatikan di pengaturan.
- Di Android, akses notifikasi dipakai hanya untuk mengetahui lagu yang sedang diputar. Isi notifikasi tidak dibaca.
- Pengaturan dan lirik yang pernah dibuka tersimpan di folder `data` di sebelah aplikasi (Windows) atau di `~/Library/Application Support/Gumam` (Mac), dan di penyimpanan aplikasi (Android).

## Hapus aplikasi

Matikan "Jalan otomatis saat Windows menyala" di pengaturan bila pernah dinyalakan, tutup Gumam dari ikon tray, lalu hapus foldernya. Di Mac, matikan "Buka saat login", keluar dari Gumam lewat ikon di bilah menu, lalu hapus dari Applications. Di Android, cukup copot seperti aplikasi lain.

## Keterbatasan

- Tidak semua lagu punya lirik di LRCLIB. File `.lrc` sendiri bisa dimuat dari pengaturan.
- Lirik Jepang yang memakai kanji baru bisa dilatinkan bila paket bahasa Jepang terpasang di Windows.
- Iklan hanya dikenali di aplikasi Spotify, bukan di browser.

## Masukan

Ada bug atau ide? Tulis di [Issues](https://github.com/demsdivo11/gumam/issues).

## Lisensi

Gratis dipakai, tetapi bukan open source. Aplikasinya tidak boleh dijual, diubah, atau diunggah ulang tanpa izin. Selengkapnya di [LICENSE](LICENSE).

Lirik dan sampul lagu adalah milik pemegang haknya masing-masing. Gumam tidak berafiliasi dengan Spotify atau LRCLIB.

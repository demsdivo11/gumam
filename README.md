<p align="center"><img src="gambar/logo.svg" width="112" alt="Logo Gumam: huruf G yang sedang bernyanyi"></p>

<h1 align="center">Gumam</h1>

<p align="center">Lirik melayang untuk Windows, supaya bisa ikut bernyanyi sambil bekerja atau ngoding.</p>

<p align="center"><a href="https://github.com/demsdivo11/gumam/releases/latest"><b>Unduh versi terbaru</b></a></p>

![Gumam mode kartu dengan latar kaca di atas editor kode](gambar/kartu.png)

Gumam mengikuti lagu yang sedang diputar di aplikasi Spotify atau pemutar lain, lalu menampilkan liriknya di atas jendela apa pun. Gratis, tanpa akun, dan tanpa login.

## Pasang

1. Unduh ZIP dari [halaman rilis](https://github.com/demsdivo11/gumam/releases/latest), lalu ekstrak ke folder mana saja.
2. Buka `Gumam.exe`, lalu putar lagu di aplikasi Spotify. Untuk pemutar lain, ubah "Baca lagu dari" di pengaturan.

Windows mungkin menampilkan peringatan SmartScreen karena aplikasinya belum punya tanda tangan digital. Kalau Anda percaya sumbernya, pilih **More info > Run anyway**. Kode SHA-256 tiap unduhan ada di catatan rilisnya.

Butuh Windows 10 versi 2004 ke atas, 64-bit. Sejauh ini baru diuji di Windows 10 22H2.

## Fitur

- **Empat mode:** Kartu, Pil (satu baris), Teks (lirik saja), dan Album (sampul besar)
- **Latar kaca** dengan sudut membulat, tingkat keburaman, dan warna yang bisa diatur
- **Lirik sinkron** yang bisa diklik untuk lompat ke baris itu, dengan geser waktu per lagu
- **Huruf Latin** untuk lirik Korea, Mandarin, Jepang, dan lainnya, tanpa internet
- **Gambar lirik** untuk story atau status, disalin atau disimpan sebagai PNG
- **Kontrol pemutar:** putar, lompat, acak, ulangi, dan volume khusus aplikasi musiknya
- **Tembus klik:** mouse melewati widget, dan widget memudar supaya yang di baliknya terbaca
- **Menghilang saat iklan** di aplikasi Spotify, lalu muncul lagi begitu lagu berikutnya mulai

| Pil | Album |
| --- | --- |
| ![Mode pil, satu baris lirik](gambar/pil.png) | ![Mode album dengan sampul besar](gambar/album.png) |

| Latar dari sampul | Pengaturan |
| --- | --- |
| ![Mode kartu dengan latar dari sampul album](gambar/sampul.png) | ![Jendela pengaturan Gumam](gambar/pengaturan.png) |

Lagu, lirik, dan sampul di gambar ini hanya contoh.

## Cara pakai

| Aksi | Caranya |
| --- | --- |
| Pindah | Seret widget ke mana saja |
| Kunci / buka posisi | Klik ikon gembok (muncul saat mouse di atas widget) |
| Ubah ukuran | Seret sudut kanan bawah |
| Ganti kartu / pil | Klik dua kali |
| Mode album | Klik sampul di kartu |
| Lompat ke satu baris | Klik baris liriknya |
| Menu | Klik kanan widget atau ikon tray |
| Tampil / sembunyi | `Ctrl+Alt+Shift+L` |
| Tembus klik | `Ctrl+Alt+Shift+K` |
| Ganti mode | `Ctrl+Alt+Shift+M` |

## Privasi

- Judul, artis, album, dan durasi lagu dikirim ke [lrclib.net](https://lrclib.net) untuk mencari lirik. Tidak ada data lain yang dikirim.
- Gelombang di mode Pil dihitung di memori dari suara yang keluar dari PC. Tidak direkam, dan bisa dimatikan di pengaturan.
- Pengaturan dan lirik yang pernah dibuka tersimpan di folder `data` di sebelah aplikasi.

## Hapus aplikasi

Matikan "Jalan otomatis saat Windows menyala" di pengaturan bila pernah dinyalakan, tutup Gumam dari ikon tray, lalu hapus foldernya.

## Keterbatasan

- Tidak semua lagu punya lirik di LRCLIB. File `.lrc` sendiri bisa dimuat dari pengaturan.
- Lirik Jepang yang memakai kanji baru bisa dilatinkan bila paket bahasa Jepang terpasang di Windows.
- Iklan hanya dikenali di aplikasi Spotify, bukan di browser.

## Masukan

Ada bug atau ide? Tulis di [Issues](https://github.com/demsdivo11/gumam/issues).

## Lisensi

Gratis dipakai, tetapi bukan open source. Aplikasinya tidak boleh dijual, diubah, atau diunggah ulang tanpa izin. Selengkapnya di [LICENSE](LICENSE).

Lirik dan sampul lagu adalah milik pemegang haknya masing-masing. Gumam tidak berafiliasi dengan Spotify atau LRCLIB.

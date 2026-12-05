# Wisata Sumatera Utara (Tugas Rutin 6)

Nama: Natasha Patricia Nainggolan  | NIM: 4243550006  | Mata kuliah: Pemrograman Mobile, Pertemuan 6

Aplikasi Flutter katalog 8 destinasi wisata Sumatera Utara dengan layout
responsif (360–1280 dp) dan navigasi adaptif memakai go_router.

## Rute

| Rute | Halaman |
|---|---|
| `/` | DaftarDestinasi |
| `/destinasi/:id` | DetailDestinasi (id tidak valid → halaman 404) |
| `/tentang` | Tentang |
| rute lain | Halaman 404 (`errorBuilder`) |

## Keputusan Responsif

Keputusan responsif pada aplikasi disesuaikan dengan lebar layar agar tampilan tetap nyaman di berbagai ukuran perangkat. Jumlah kolom grid diatur menggunakan LayoutBuilder yaitu dua kolom untuk lebar di bawah 600dp, tiga kolom untuk lebar dibawah 900dp, dan empat kolom untuk tiga ukuran di atasnya. Pendekatan ini digunakan agar perhitungan mengikuti lebar area grid yang sebenarnya. Tinggi kartu ditetapkan sebesar 200dp untuk menjaga konsistensi tampilan dan mencegah konten mengalami overflow ketika jumlah kolom berubah.
Di bagian navigasi, aplikasi menggunakan NavigatorBar untuk layar dengan lebar dibawah 840dp dan NavigationRail untuk layar yang lebih lebar. Pengaturan ini mempertimbangkan kenyamanan penggunaan pada layar kecil serta ketersediaan ruang horizontal pada layar besar. Sementara itu, halaman detail menggunakan satu kolom untuk layar di bawah 700dp dan dua kolom untuk layar 700dp ke atas dengan gambar di sebelah kiri dan informasi di sebelah kanan. Komponen Stack dan Positioned juga diterapkan untuk menampilkan gradien, iko, chip kategori, serta judul di atas gambar utama.
Untuk mencegah terjadinya overflow, teks dibatasi menggunakan maxLines dan ellipsis, sedangkan konten yang panjang dibungkus dengan SingleChildScrollView. Selain itu, halaman Tentang menggunakan ConstainedBox untuk membatasi lebar konten. Seluruh pengaturan tersebut bertujuan menjaga tampilan aplikasi tetap responsif dan rapi pada rentang ukuran layar 360-1280dp.

## Cara Menjalankan
flutter run -d chrome

<div align="center">

# DZRL

Taskbar pengganti dan DZRL Island untuk Windows 11. Gratis, ditulis dengan Rust, mendukung 15 bahasa.

[![Versi](https://img.shields.io/badge/versi-0.7.10-blue)](../../releases/latest)
![Platform](https://img.shields.io/badge/Windows_11-x64-0078D4)
[![Lisensi](https://img.shields.io/badge/lisensi-Freeware-success)](LICENSE.txt)

![Rust](https://img.shields.io/badge/Rust-2021-000000?logo=rust&logoColor=white)
![windows-rs](https://img.shields.io/badge/windows--rs-0.62-5C2D91)
![API](https://img.shields.io/badge/API-Win32_%7C_WinRT-0078D4)
![Grafis](https://img.shields.io/badge/grafis-Direct2D_%7C_Direct3D_11_%7C_Composition-107C10)
![Installer](https://img.shields.io/badge/installer-Inno_Setup-264B99)
![LibreOffice](https://img.shields.io/badge/konversi-LibreOffice-18A303?logo=libreoffice&logoColor=white)

[**Unduh rilis terbaru**](../../releases/latest)

[Pemasangan](#pemasangan) · [Fitur](#fitur) · [Data dan privasi](#data-dan-privasi) · [Keterbatasan](#keterbatasan) · [Lisensi](#lisensi)

</div>

DZRL menaruh Taskbar di bagian bawah layar dan DZRL Island di tengah atas layar. Taskbar memuat aplikasi yang disematkan dan yang sedang berjalan. DZRL Island menyatukan kontrol musik, rak berkas, sesi fokus, daftar tugas, dan panel kontrol. Antarmukanya digambar secara native, tanpa Electron maupun web view.

## Unduhan

| Berkas | Keterangan |
|---|---|
| `DZRL-Setup-0.7.10.exe` | Installer, disarankan untuk sebagian besar pengguna |
| `DZRL-0.7.10-win-x64.zip` | Versi tanpa installer |
| `SHA256SUMS.txt` | Untuk memeriksa keutuhan unduhan |

Semua berkas tersedia di halaman [Releases](../../releases/latest).

## Pemasangan

DZRL memerlukan Windows 11 64-bit dan ruang kosong sekitar 650 MB.

### Dengan installer

1. Jalankan `DZRL-Setup-0.7.10.exe`.
2. Installer belum ditandatangani secara digital, sehingga Windows SmartScreen dapat menampilkan peringatan. Pilih **More info** (**Info selengkapnya**), lalu **Run anyway** (**Tetap jalankan**).
3. Pilih pemasangan untuk Anda sendiri (tanpa hak administrator) atau untuk semua pengguna (perlu hak administrator). Pilihan untuk semua pengguna dapat menjalankan DZRL setiap kali akun mana pun masuk ke Windows.

### Tanpa installer

Ekstrak `DZRL-0.7.10-win-x64.zip`, lalu jalankan `dzrl.exe`. Ketiga berkas berikut harus berada di folder yang sama.

| Berkas | Fungsi |
|---|---|
| `dzrl.exe` | Aplikasi utama |
| `dzrl-guard.exe` | Memulihkan taskbar Windows jika DZRL tertutup secara paksa |
| `dzrl-hook.exe` | Helper Alt+Tab, hanya dipakai bila Alt+Tab DZRL dinyalakan dan Anda mengizinkannya berjalan sebagai administrator |

### Memeriksa keutuhan unduhan

Jalankan perintah ini di PowerShell, lalu cocokkan hasilnya dengan isi `SHA256SUMS.txt`.

```powershell
Get-FileHash .\DZRL-Setup-0.7.10.exe
```

### Menghapus

Hapus DZRL melalui **Pengaturan Windows → Aplikasi**. Saat proses penghapusan, Anda dapat memilih apakah pengaturan DZRL ikut dihapus. Untuk berpindah antara versi installer dan versi tanpa installer, hapus DZRL terlebih dahulu.

## Fitur

### Taskbar

- Ikon membesar saat disorot kursor, dengan penanda aplikasi yang sedang berjalan dan pratinjau jendela secara langsung.
- Klik kanan aplikasi untuk menyematkan, melepas, atau menutupnya. Klik kanan tombol Start untuk menambahkan aplikasi. Urutan ikon dapat diubah dengan menyeretnya.
- Enam gaya di **Pengaturan → Taskbar → Gaya**: Klasik, Bar Tengah, Bar Kiri, Kapsul, Panggung, dan Pojok.
- Bar Tengah (ringkas, selebar isinya) dan Bar Kiri (selebar layar) bekerja seperti panel KDE Plasma atau GNOME: DZRL Island di atas layar mati otomatis, dan di kanan bar muncul tombol ikon tersembunyi, widget island, serta jam. Bar Kiri memuat Sedang Diputar, Rak Berkas, Sesi Fokus, Daftar Tugas, dan Panel Kontrol; Bar Tengah hanya Panel Kontrol, halaman lain dipilih lewat tab di panelnya.
- Saat ada lagu, kedua bar menampilkan pemutar mini (sampul, judul, visualizer, serta tombol mundur, putar atau jeda, dan maju) yang hilang sendiri bila tidak ada media. Lirik tersinkron muncul saat sampul atau judul disorot; pada Bar Kiri, lirik tampil di ruang kosong bar. Halamannya terbuka di atas bar, begitu juga notifikasi perangkat, rapat, dan pengingat. Progres unduhan tampil di atas layar seperti DZRL Island.
- Ikon aplikasi dan tombol Start dapat diganti di **Pengaturan → Taskbar → Ikon aplikasi**. Ikon File Explorer tersedia dalam versi Bundzo, minimal, atau bawaan Windows, dan ikon tombol Start dapat memakai logo bawaan Windows.
- Tersedia efek perkecil jendela (Corong atau Mengecil), folder Unduhan, tempat sampah yang dapat dinyalakan atau dimatikan di Pengaturan, serta pintasan angka Taskbar (`Win+1` sampai `Win+0`, juga dengan `Shift`, saat taskbar Windows disembunyikan).
- Cara tampil: Beri ruang, Di atas jendela, atau Sembunyi otomatis. Sembunyi otomatis adalah bawaan untuk Taskbar dan DZRL Island.
- Saat DZRL diatur berjalan ketika masuk Windows, taskbar Windows disiapkan tetap tersembunyi sejak sesi sebelumnya. Taskbar dan DZRL Island muncul bersamaan tanpa menunggu Explorer selesai dimuat, lalu taskbar Windows disembunyikan begitu Explorer siap. Jika DZRL tidak berjalan, arahkan kursor ke tepi bawah layar untuk memunculkan taskbar Windows.
- **Pengaturan → Umum → Prioritas tinggi** menjalankan DZRL dengan prioritas proses tinggi. Sakelar ini mati secara bawaan dan langsung berlaku tanpa memulai ulang DZRL.

### DZRL Island

DZRL Island berupa pil di tengah atas layar. Arahkan kursor atau klik untuk membukanya, lalu berpindah halaman melalui tab di kiri atas atau dengan menggulir. Pada gaya Bar Tengah dan Bar Kiri, pil ini digantikan widget di bar bawah.

| Halaman | Isi |
|---|---|
| Sedang Diputar | Kontrol musik, lirik, dan visualizer dengan warna pilihan |
| Rak Berkas | Simpan berkas, kirim ke ponsel melalui kode QR, salin, buka dengan aplikasi lain, dan aksi cepat |
| Sesi Fokus | Timer, sesi fokus, dan kalender Windows |
| Daftar Tugas | Tugas dan pengingat (`Ctrl+Alt+N`) |
| Panel Kontrol | Wi-Fi, Bluetooth, volume, kecerahan, tangkapan layar, output suara, dan sakelar cepat |

- Progres unduhan, pengingat rapat, dan notifikasi perangkat tersambung ikut tampil di DZRL Island.
- Cuaca sesuai lokasi Anda (ikon kondisi, suhu, dan nama kota) tampil di pil dan di bagian atas halaman yang terbuka. Arahkan kursor ke sana untuk melihat perkiraan lima jam ke depan, kelembapan, angin, dan curah hujan. Cuaca menyala secara bawaan dan dimatikan di **Pengaturan → DZRL Island → Isi yang ditampilkan**.
- Arahkan kursor ke tanggal di bagian atas, atau klik, untuk melihat kalender satu bulan beserta acara Kalender Windows.
- Tombol **^** di sebelah ikon roda gigi membuka ikon tersembunyi milik taskbar Windows, termasuk saat taskbar itu disembunyikan. Pada gaya Bar Tengah dan Bar Kiri, tombol ini hanya ada di bar.

### Panel Kontrol

Ikon bulat Wi-Fi dan Bluetooth menyalakan atau mematikan radio, sedangkan bagian lain pada barisnya membuka daftar jaringan atau perangkat. Seperti di Windows, klik sebuah jaringan atau perangkat untuk memunculkan tombolnya.

| Pilihan | Tombol |
|---|---|
| Jaringan Wi-Fi yang tersambung | Putuskan, Lupakan |
| Jaringan Wi-Fi tersimpan | Sambungkan, Lupakan |
| Jaringan Wi-Fi baru | Sambungkan, lalu ketik kata sandi dan tekan Enter |
| Perangkat audio Bluetooth (headset, speaker) | Sambungkan atau Putuskan, Lupakan |
| Perangkat Bluetooth lain | Lupakan |

Jika kata sandi salah, jaringannya tidak disimpan dan DZRL memberi tahu Anda. Jaringan kantor (802.1X) dan jaringan WEP disambungkan melalui daftar jaringan Windows.

Mode pesawat, hotspot seluler, dan Lampu malam dapat diubah langsung. Cast, Proyeksikan, dan Teks langsung membuka panel Windows, sedangkan Berbagi sekitar dan Aksesibilitas membuka Pengaturan Windows.

### Alt+Tab

DZRL dapat menggantikan pengalih jendela bawaan Windows. Fitur ini mati secara bawaan dan dinyalakan di **Pengaturan → Umum → Alt+Tab**. Jika dimatikan lagi, Alt+Tab Windows kembali bekerja.

| Tombol | Aksi |
|---|---|
| **Alt+Tab** | Maju |
| **Shift+Tab** atau panah kiri, sambil menahan Alt | Mundur |
| **Esc** | Membatalkan |
| Klik kartu | Berpindah ke jendelanya |
| Klik tombol silang pada kartu | Menutup jendela |

- Ketukan cepat langsung berpindah ke jendela sebelumnya. Kartu jendela baru muncul bila Alt ditahan sekejap.
- Sepuluh gaya: 3D CoverFlow, Present Windows, 3D Flip, Horizontal Slide, Exposé, Acrylic, Zoom & Scale, 3D Carousel, Fade & Blur, dan Holographic.
- Saat fitur dinyalakan, DZRL meminta izin administrator satu kali untuk mendaftarkan `dzrl-hook.exe`, supaya Alt+Tab juga bekerja ketika jendela administrator aktif. Bila izin ditolak, yang tampil pada jendela tersebut adalah Alt+Tab Windows.
- Panel Windows Search atau Start yang sedang terbuka akan ditutup saat Alt+Tab muncul, dan teks yang belum selesai diketik di dalamnya hilang.

### Konversi berkas

Seret berkas ke DZRL Island, lalu pilih zona **Aksi cepat**. Tombol yang tampil menyesuaikan jenis berkas, dan hasilnya disimpan di folder yang sama.

| Berkas asal | Hasil |
|---|---|
| Gambar | Ukuran 50%, JPG, PNG, atau PDF (beberapa gambar digabung) |
| Word, Excel, PowerPoint | PDF |
| HTML | PDF, melalui Microsoft Edge bawaan Windows |
| PDF | Word, JPG, PowerPoint, atau PDF/A |
| Semua jenis berkas | ZIP |

Microsoft Office tidak diperlukan karena dokumen diproses oleh LibreOffice yang disertakan dalam DZRL. Konversi berjalan sebagai proses terpisah yang ditutup setelah selesai, sehingga tidak memakai memori saat tidak digunakan. Konversi dokumen pertama memerlukan waktu lebih lama daripada konversi berikutnya.

### Tampilan

- Tersedia 13 template untuk DZRL Island dan Taskbar: Grafit, Samudra, Aurora, Senja, Sakura, Anggur, Terminal, Orbit, Kontur, Gelombang, Claymorphism, Neomorphism, dan Maximalism. Pilihan bawaannya Polos.
- Claymorphism, Neomorphism, dan Maximalism juga mengubah bentuk seluruh antarmuka.
- **Pengaturan → Tampilan → Tema** memasang satu template sekaligus ke DZRL Island, Taskbar, dan warna aksen.
- Saat template Polos dipakai, bahan (Buram atau Kristal), keburaman, dan transparansi dapat diatur di **Pengaturan → Taskbar → Kaca** dan **Pengaturan → DZRL Island → Template**.
- Jendela Pengaturan punya transparansi sendiri di **Pengaturan → Tampilan → Jendela Pengaturan**, sampai 100%, serta pengatur keburaman. Saat dibuat tembus, jendelanya menjadi hitam buram dengan teks putih agar tetap terbaca; keburaman 0% bersama transparansi 100% membuat latarnya bening total.
- Motif bergerak pada template berhenti saat DZRL Island tersembunyi, saat aplikasi layar penuh berjalan, atau saat Kurangi animasi diaktifkan.
- Saat tidak ada aktivitas, mata Bundzo berkedip dan melirik di DZRL Island. Fitur ini dapat dimatikan di **Pengaturan → DZRL Island → Saat diam**.

### Membuka Pengaturan dan keluar

Buka Pengaturan melalui ikon roda gigi di DZRL Island atau ikon DZRL di area notifikasi. Jendelanya bisa digulir dengan roda tetikus atau dengan menyeret bilah gulir. Bahasa dipilih di **Pengaturan → Umum → Bahasa**: Indonesia, Inggris, Mandarin, Spanyol, Prancis, Arab RTL, Rusia, Portugis, Jerman, Jepang, Hindi, Korea, Italia, Turki, dan Belanda. Jika DZRL Island dimatikan, Pengaturan juga dapat dibuka dengan menjalankan DZRL sekali lagi. Untuk keluar, pilih **Pengaturan → Umum → Keluar** atau gunakan menu ikon di area notifikasi.

## Data dan privasi

Pengaturan disimpan di `%APPDATA%\DZRL`.

- DZRL tidak mengirim telemetri dan tidak memeriksa pembaruan.
- Jika berkas `.lrc` lokal tidak tersedia, judul, artis, album, dan durasi lagu dikirim ke [LRCLIB](https://lrclib.net) untuk mencari lirik. Fitur ini dapat dimatikan di Pengaturan.
- Fitur Kirim ke HP menjalankan server web sementara di jaringan lokal dengan tautan acak, dan berhenti setelah 15 menit tanpa aktivitas.
- Konversi HTML ke PDF menjalankan skrip pada halaman tersebut, sama seperti saat dibuka di peramban.
- Kata sandi Wi-Fi yang Anda ketik di Panel Kontrol diserahkan ke Windows dan disimpan sebagai profil jaringan Windows, sama seperti bila disambungkan dari taskbar Windows. DZRL tidak menyimpan atau mencatatnya.
- Cuaca menyala secara bawaan. DZRL membaca lokasi dari Windows, lalu mengirim koordinat yang dibulatkan (ketelitian sekitar 1 km) ke [MET Norway](https://api.met.no) kira-kira tiap 30 menit. Nama kota dicocokkan di komputer Anda dengan daftar yang ikut dipaketkan. Matikan Cuaca di Pengaturan jika tidak ingin lokasi dipakai. Pada gaya Bar Tengah dan Bar Kiri cuaca selalu menyala; untuk menghentikannya, matikan akses lokasi di Windows atau pilih gaya lain.

## Keterbatasan

- Tombol **^** untuk ikon tersembunyi taskbar Windows membaca label sistem dari berkas bahasa Windows terpasang sehingga mendukung berbagai bahasa Windows; pada tata letak Windows yang berubah drastis, buka langsung taskbar bawaan sebagai cadangan.
- Mode pesawat, Lampu malam, dan pemilihan output suara memakai antarmuka Windows yang tidak terdokumentasi, sehingga dapat berhenti berfungsi setelah pembaruan Windows.
- Daftar Wi-Fi dan cuaca memerlukan izin akses lokasi Windows.
- Jaringan Wi-Fi tersembunyi belum dapat disambungkan dari Panel Kontrol.
- Perangkat audio Bluetooth hanya dapat disambungkan bila sedang menyala dan berada dalam jangkauan. DZRL mengenalinya dari nama perangkat suaranya, sehingga perangkat yang namanya tidak muncul di sana tidak mendapat tombol Sambungkan. Windows tidak menyediakan cara resmi untuk menyambung perangkat Bluetooth lain, jadi perangkat itu hanya dapat dilupakan.
- Tombol Batal pada Kirim ke HP tidak menghentikan unduhan yang sedang berjalan.
- Tata letak dokumen Office hasil konversi dapat berbeda dari Microsoft Office, terutama jika font yang dipakai tidak tersedia.
- Konversi PDF ke Word menghasilkan kotak-kotak teks, sehingga paragraf dan tabel tidak mudah disunting. Hasil PowerPoint dan PDF/A berupa gambar setiap halaman.
- Berkas yang dilindungi kata sandi tidak didukung.
- Wizard installer mendukung 13 bahasa bawaan Inno Setup (Inggris sebagai cadangan untuk bahasa Windows tanpa berkas `.isl`, termasuk Indonesia, Mandarin, dan Hindi).

## Dukung pengembangan

Jika DZRL bermanfaat, Anda dapat mendukung pengembangannya melalui QRIS **DzrlDev**. Donasi bersifat sukarela. Sebelum membayar, pastikan nama penerima di aplikasi pembayaran Anda sesuai. QRIS yang sama dapat dibuka dari aplikasi melalui tombol **Belikan aku kopi** di Pengaturan DZRL.

<div align="center">
<img src="belikanakukopi.jpeg" alt="Kode QRIS DzrlDev, NMID ID1026651023313" width="320">
</div>

## Lisensi

DZRL gratis dipakai untuk keperluan pribadi maupun kerja. Installer dan zip resmi boleh dibagikan ulang secara utuh dan gratis, tetapi tidak untuk dijual. Source code tidak termasuk dalam lisensi ini. Ketentuan lengkap tersedia di [LICENSE.txt](LICENSE.txt).

Lisensi pustaka pihak ketiga tercantum di [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). DZRL menyertakan [LibreOffice](https://www.libreoffice.org) dari The Document Foundation (MPL-2.0), dengan teks lisensi di folder `office`.

Data cuaca berasal dari [MET Norway](https://www.met.no) dan daftar kota dari [GeoNames](https://www.geonames.org), keduanya berlisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Lirik yang dicari lewat internet berasal dari [LRCLIB](https://lrclib.net); hak cipta lirik tetap milik pemegang haknya.

Copyright © 2026 Ilham Fajri.

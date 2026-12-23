[English](README.md)

# Haz-Notch

Notch hidup di tepi atas layar. Diam sampai kursor mendekat, lalu terbuka mulus menjadi kontrol musik, shelf
file, tugas, Bluetooth, dan monitor hardware.

![Halaman musik](images/music.png)

## Memasang
1. Pasang [Windhawk](https://windhawk.net) (diuji dengan versi 1.7.3 di Windows 11).
2. Di Windhawk pilih **Create a New Mod**, ganti isinya dengan [haz-notch.wh.cpp](haz-notch.wh.cpp), lalu
   tekan **Compile Mod**.
3. Notch muncul di atas monitor utama. Bahasa mengikuti Windows, dan bisa diubah di **Settings > Language**.

Di Windows 10, material kaca memakai wallpaper, bukan isi layar langsung, karena Windows 10 selalu
menggambar bingkai kuning saat layar ditangkap. Windows 10 belum diuji.

## Halaman
- **Musik**: sampul, judul, progress, dan tombol putar untuk semua aplikasi di kontrol media Windows.
- **Shelf & clipboard**: seret file atau gambar dari browser ke notch, lalu seret keluar ke tempat lain.
  Di sebelahnya ada riwayat clipboard teks.
- **Tugas & pomodoro**: ketik "Rapat 13:30" untuk mendapat pengingat, plus timer fokus.
- **Bluetooth**: perangkat, status, baterai, dan sambung/putus perangkat audio.
- **Hardware**: CPU, GPU, RAM, disk, jaringan, dan baterai.
- **Waktu sholat** (opsional): tambahkan `prayer` ke daftar halaman. Dihitung di PC tanpa internet, dengan
  pengingat dan jeda musik otomatis.

![Shelf dan clipboard](images/shelf.png)
![Monitor hardware](images/hardware.png)

## Mata robot
Di desktop kosong tanpa musik, notch menampilkan mata robot yang berkedip, mengikuti kursor, dan tertidur saat
PC didiamkan. Setiap 10 menit (bisa diatur) robot muncul dan melambaikan tangan.

![Robot melambai](images/robot.png)

## Perlu diketahui
- **Screenshot**: dengan material kaca, notch tidak ikut terekam di screenshot. Pilih
  **Sumber kaca = Wallpaper saja** kalau ingin notch terlihat.
- **Privasi**: tidak ada data yang dikirim dan tidak ada telemetri. Akses internet hanya untuk mengunduh
  gambar yang Anda seret dari halaman web ke shelf.
- Game *exclusive fullscreen* tidak bisa ditimpa jendela apa pun, termasuk notch ini.

## Kredit dan lisensi
Lihat [README.md](README.md#credits). Lisensi [MIT](LICENSE).

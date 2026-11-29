# 🌸 Belajar Nihongo

Web belajar bahasa Jepang level **N5 → N3** dalam satu file HTML. Isinya: kana + latihan menulis (dengan tulisan yang otomatis dirapikan), kosakata, pola kalimat, kanji, survival di Jepang, dan kuis. Bisa dibuka langsung di browser HP atau dipasang sebagai APK.

## ✨ Yang baru di v1.3

- Latihan menulis kana: tulisan dirapikan otomatis, lalu diberi **skor kemiripan** dan bintang
- Kosakata baru: hewan, makanan, tempat, kata sifat, cuaca, kata kerja tambahan, kata N4 dan N3
- Bab survival baru: di stasiun, belanja, dan keadaan darurat
- Ketuk kartu kata atau baris romaji untuk mendengar pengucapannya (suara perempuan, offline)
- Animasi transisi slide yang lebih halus

## 📱 Unduh

Ambil APK terbaru di tab **Releases**. Rilis dibuat otomatis oleh GitHub Actions setiap file `VERSION` atau APK diperbarui.

## 📖 Cerita di balik proyek ini

Proyek ini dibuat sepenuhnya dari sebuah **Oppo A16e**: RAM 3 GB, storage 32 GB, chipset Helio P22. HP ini sudah dirawat sejak 2021 dan sampai sekarang masih aman. Cuma anti goresnya yang kena.

Tidak ada laptop. Semua dikerjakan dari layar HP, mulai dari menulis kode, merapikan, sampai membangun APK dan upload ke GitHub lewat Termux.

Ya, banyak yang tidak mulus:
- storage yang tinggal sedikit, jadi harus pintar-pintar memilih apa yang dipasang
- RAM yang pas-pasan, jadi tiap fitur diuji dulu supaya tetap ringan
- perintah Termux yang salah folder, push yang ditolak, dan diulang sampai berhasil
- suara huruf yang sempat kresek-kresek, lalu diganti dan dibuat ulang sampai bersih
- layar loading yang sempat dobel, dirapikan sampai tinggal satu

Prosesnya pelan, satu perbaikan kecil per hari. Tapi justru itu intinya: **HP pas-pasan bukan alasan untuk berhenti membuat sesuatu.** Aplikasi ini sengaja dibuat ringan supaya tetap jalan lancar di HP sederhana seperti ini.

Kalau kamu juga belajar dari HP yang seadanya, sabar saja. Hasilnya tetap bisa dipakai orang lain.

## 🗂 Isi repo

- `belajar-jepang.html`: file utama (sama dengan `index.html`, supaya bisa dipakai di GitHub Pages)
- `Belajar-Nihongo.apk`: aplikasi Android
- `LICENSE`: Lisensi MIT
- `VERSION`: nomor versi untuk rilis otomatis
- `.github/workflows/release.yml`: pembuat rilis otomatis

## 📄 Lisensi

Dirilis dengan [Lisensi MIT](LICENSE).

# DayVoice

Mengubah script menjadi suara bahasa Indonesia dengan [VoxCPM2](https://github.com/OpenBMB/VoxCPM), satu suara tetap untuk tiap tokoh. Berjalan di Google Colab, tidak ada yang dipasang di laptop.

[![Buka di Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ipdayu/DayVoice/blob/main/DayVoice.ipynb)

1. Di Colab, pilih **Runtime > Change runtime type > T4 GPU**, lalu **Runtime > Run all**.
2. Izinkan akses Google Drive, lalu buka tautan aplikasi yang muncul di paling bawah.
3. Tempel script atau ambil dari file .txt, lalu klik **Lanjut**. Satu dialog per baris:

   ```text
   Budi: Selamat pagi semuanya!
   Sari (ceria): Pagi, Budi!
   ```

   Script ElevenLabs (`01-budi.mp3`, lalu `[whispers] dialog` di bawahnya) juga terbaca.
4. Untuk tiap tokoh, klik **Buat 3 contoh suara**, dengarkan, lalu **Pakai** satu. Rekaman 10-20 detik juga bisa dipakai.
5. Klik **Uji 1 dialog per tokoh**. Kalau cocok, klik **Buat semua**. Dialog yang kurang pas bisa diulang dengan **Ulangi**.

Kalau halaman tertutup atau dimuat ulang, pekerjaan terakhir dilanjutkan.

Hasil tersimpan berurutan di Google Drive: `DayVoice/4-suara/Eps 01/01_Budi.wav`, `02_Sari.wav`, dan seterusnya.

Jangan unggah rekaman suara ke repo ini karena isinya bisa dilihat semua orang.

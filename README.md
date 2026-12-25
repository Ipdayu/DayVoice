# DayVoice

Mengubah script menjadi suara bahasa Indonesia dengan [VoxCPM2](https://github.com/OpenBMB/VoxCPM), satu suara tetap untuk tiap tokoh. Berjalan di Google Colab, tidak ada yang dipasang di laptop.

[![Buka di Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ipdayu/DayVoice/blob/main/DayVoice.ipynb)

1. Di Colab, pilih **Runtime > Change runtime type > T4 GPU**, lalu **Runtime > Run all**.
2. Izinkan akses Google Drive, lalu buka tautan aplikasi yang muncul di paling bawah.
3. Tempel script, satu dialog per baris:

   ```text
   Budi: Selamat pagi semuanya!
   Sari (ceria): Pagi, Budi!
   ```

4. Beri tiap tokoh suara, dari deskripsi atau rekaman 10-20 detik.
5. Uji satu dialog per tokoh. Kalau cocok, klik **Buat semua**.

Hasil tersimpan berurutan di Google Drive: `DayVoice/4-suara/Eps 01/01_Budi.wav`, `02_Sari.wav`, dan seterusnya.

Jangan unggah rekaman suara ke repo ini karena isinya bisa dilihat semua orang.

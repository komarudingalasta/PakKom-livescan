# PakKom LiveScan V1.1 — Smart Vision
Upload semua file ke root repository pakkom-livescan. HTTPS diperlukan untuk kamera. Data localStorage lama dipertahankan. Tidak ada server atau library eksternal.

Mesin: normalisasi kontras lokal untuk pencarian, deteksi batas PG, fallback komponen lingkaran dengan pencocokan kisi 5×10×4, penggunaan ulang posisi yang masih tervalidasi, dan pemeriksaan orientasi. Galeri hingga 1800 piksel. Pembacaan arsiran menggunakan kontras lokal asli. Empat sudut manual tetap tersedia. Hasil ganda harus diselesaikan sebelum simpan manual.

Batasan: fallback kisi menggunakan pendekatan affine sehingga perspektif berat dapat gagal. Tracking menggunakan validasi ulang posisi, bukan optical flow. Kalibrasi template pengguna dan freeze resolusi tinggi terpisah belum tersedia. Uji perangkat dan akurasi lembar asli belum dilakukan. Jangan gunakan nilai tanpa verifikasi selama uji coba.

## V1.1.1
Pembacaan arsiran menggunakan kontras lokal, cakupan piksel gelap dan baseline relatif. Empat sensitivitas; tanda abu-abu pada jawaban kosong. Galeri fit-to-screen dan pinch zoom terpusat; Fit mengembalikan ukuran. Data lokal tetap. Ambang eksperimental, perlu validasi foto asli dan iPhone.

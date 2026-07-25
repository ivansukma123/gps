# GPS Speedometer Pro 3.1

Aplikasi web/PWA speedometer GPS dan komputer perjalanan untuk kendaraan, termasuk kendaraan listrik. Siap dipasang di GitHub Pages tanpa proses build.

## Fitur utama

- Speedometer GPS, jarak, waktu, rata-rata, maksimum, kompas, elevasi, auto-pause, filter GPS, HUD, layar penuh, wake lock.
- Peta OpenStreetMap, heatmap kecepatan, penanda, lokasi parkir, navigasi garis lurus, mode pulang-pergi, replay perjalanan.
- Impor dan ekspor GPX, CSV, cadangan/pemulihan JSON, laporan melalui cetak/PDF browser.
- Profil beberapa kendaraan dan baterai, SOC, Wh/km, biaya listrik, kesehatan baterai, siklus ekuivalen, prediksi jarak adaptif.
- Deteksi akselerasi/pengereman, skor efisiensi dan keselamatan, segmen, lap, prediksi vs hasil.
- Kontrol suara, pembacaan suara, mode sarung tangan, kunci layar, pengingat, dan deteksi berhenti mendadak sederhana.

## Memasang di GitHub Pages

1. Buat repository GitHub baru.
2. Unggah `index.html`, `manifest.webmanifest`, `sw.js`, dan `icon.svg` ke root repository.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. Buka alamat GitHub Pages melalui HTTPS.

## Catatan

- Izin lokasi dan HTTPS wajib untuk GPS browser.
- Peta memerlukan internet karena tile OpenStreetMap dimuat daring.
- Kontrol suara, notifikasi, wake lock, berbagi berkas, dan pemasangan PWA bergantung pada dukungan browser.
- GitHub Pages tidak menyediakan database pribadi. Sinkronisasi antarperangkat dilakukan melalui berkas cadangan JSON.
- Navigasi hanya arah/jarak garis lurus, bukan routing jalan dan bukan pengganti aplikasi navigasi resmi.
- Deteksi kecelakaan, SOC, sisa jarak, dan skor berkendara adalah estimasi, bukan sistem keselamatan tersertifikasi.


## Revisi 3.1

Dashboard depan kini selalu menampilkan jarak, waktu bergerak, kecepatan rata-rata, kecepatan maksimum, durasi total, waktu berhenti, pace, dan jumlah titik GPS. Ditambahkan pula persentase bergerak, titik GPS diterima/ditolak, usia data GPS, energi nominal, energi terpakai, penurunan tegangan, V/km, grafik kesehatan baterai, rekomendasi kecepatan hemat, serta kontrol replay 0,5×–5×.

KRENZI MOMENT'S — WEBSITE PHOTObooth v2
========================================

ISI PAKET
- index.html: aplikasi photobooth front-end
- frames/: 12 frame SVG transparan minimalis (Wedding, Birthday, Graduation, Event)

FITUR
- Webcam capture
- Layout 1 foto, 3 foto strip, dan 4 foto grid
- 12 frame bawaan minimalis
- Upload frame PNG/SVG dari menu Kelola Frame
- Kategori, nama frame, hapus frame
- Simpan frame lokal pada browser dan ekspor/impor backup JSON
- Komposisi foto dengan overlay frame dan unduh JPG

CARA MENJALANKAN DI WINDOWS
1. Ekstrak ZIP.
2. Buka folder hasil ekstrak.
3. Buka CMD/Terminal di folder tersebut.
4. Jalankan: py -m http.server 8000
5. Buka browser: http://localhost:8000
6. Izinkan akses webcam.

PENTING
- Kamera biasanya hanya aktif pada HTTPS atau localhost.
- Frame tambahan tersimpan di localStorage browser/perangkat yang dipakai. Ekspor JSON untuk backup.
- Ini adalah paket front-end/prototipe lokal, belum backend produksi. Data frame dan hasil foto belum otomatis tersinkron ke perangkat lain.
- Untuk website online multi-operator/pelanggan dibutuhkan hosting HTTPS, backend/database, autentikasi admin, dan penyimpanan file server/cloud.
- Frame bawaan menggunakan SVG transparan. Jika mengunggah frame sendiri, gunakan ukuran sesuai layout dan pastikan area foto transparan. Untuk hasil paling akurat, gunakan desain dengan area foto yang sesuai template komposisi.

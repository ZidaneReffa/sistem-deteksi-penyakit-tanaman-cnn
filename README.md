# CassavaCare

Kerangka folder proyek aplikasi deteksi penyakit daun singkong berbasis citra menggunakan CNN.

## Komponen

- `frontend/`: template HTML, CSS, JavaScript, dan aset antarmuka.
- `backend/`: aplikasi Flask, routes, services, dan file unggahan sementara.
- `database/`: skema SQL dan utilitas inisialisasi database.
- `machine_learning/`: skrip persiapan dataset, training, evaluasi, dan penyimpanan model.
- `data/`: dataset mentah dan hasil preprocessing.
- `tests/`: pengujian unit dan integrasi.
- `docs/`: diagram UML dan dokumentasi visual.
- `instance/`: file konfigurasi/SQLite lokal saat aplikasi berjalan.

## Catatan

Ini adalah kerangka folder awal. File program, koneksi database, route Flask, model CNN, dan halaman web akan diimplementasikan pada tahap berikutnya.

Dataset Kaggle dan file model tidak disertakan. Letakkan gambar berlabel pada `data/raw/train_images/` dan file CSV label pada `data/raw/` setelah dataset diunduh.

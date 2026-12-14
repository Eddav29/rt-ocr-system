# RT OCR System — Sistem Pendataan Warga RT Berbasis OCR

Sistem pendataan warga tingkat RT yang mengintegrasikan aplikasi web **Laravel** dengan layanan **FastAPI OCR** berbasis **YOLO** dan **PaddleOCR** untuk ekstraksi otomatis dokumen identitas (**KTP**, **SIM**, dan **KTM**) secara lokal.

---

## Arsitektur Sistem

```mermaid
flowchart LR
    User["Browser (Warga / Ketua RT / Sekretaris)"] --> Nginx["Nginx"]
    Nginx --> Laravel["Laravel App (PHP-FPM)"]
    Laravel --> MySQL[("MySQL 8.4")]
    Laravel --> Redis[("Redis 7.4")]
    Redis --> Worker["Laravel Queue Worker & Scheduler"]
    Laravel -->|HTTP + X-Service-Key| FastAPI["FastAPI OCR Service"]
    Worker -->|HTTP + X-Service-Key| FastAPI
    FastAPI --> YOLO["YOLO Detector (KTP / SIM / KTM)"]
    FastAPI --> Paddle["PaddleOCR (PP-OCRv6)"]
```

---

## Struktur Repositori

| Direktori | Deskripsi |
| :--- | :--- |
| [`pendataan-ocr/`](./pendataan-ocr) | Aplikasi web utama berbasis **Laravel 13 + Livewire + Tailwind CSS** (alur pengajuan warga, verifikasi Ketua RT/Sekretaris, manajemen KK, layanan administrasi, pelaporan, dan klien OCR). |
| [`fast-api/`](./fast-api) | Layanan **FastAPI** tanpa database (`POST /v1/ocr/extract`) untuk validasi kualitas gambar, deteksi field dengan **Ultralytics YOLO**, dan pengenalan teks lokal menggunakan **PaddleOCR**. |
| [`rt-ocr-compose/`](./rt-ocr-compose) | Konfigurasi **Docker Compose**, Dockerfile (PHP-FPM, Nginx, FastAPI), serta skrip operasional backup & restore untuk deployment lokal maupun server. |

---

## Fitur Utama

- **Pendataan Mandiri & Pelacakan**: Wizard pengajuan pendataan warga publik dilengkapi kode/token pelacakan serta alur revisi pengajuan.
- **Ekstraksi OCR Otomatis (KTP / SIM / KTM)**: Pembacaan dokumen identitas secara lokal untuk mengisi formulir otomatis, disertai indikator kualitas gambar dan fallback ke mode manual bila layanan OCR tidak tersedia.
- **Verifikasi & Manajemen Data Kependudukan**: Peninjauan usulan oleh Ketua RT/Sekretaris, pengelolaan data Penduduk dan Kartu Keluarga (KK), layanan administrasi warga, notifikasi, serta ekspor laporan CSV.
- **Siap Kontainer (Docker Compose)**: Orkestrasi penuh untuk Nginx, PHP-FPM, Queue Worker, Scheduler, MySQL, Redis, dan FastAPI OCR.

---

## Teknologi yang Digunakan

- **Web & Backend**: PHP 8.3, Laravel 13, Livewire 4, Tailwind CSS 4, Vite
- **Layanan OCR**: Python 3.12, FastAPI, Uvicorn, Ultralytics YOLO, PyTorch, PaddlePaddle, PaddleOCR
- **Infrastruktur & Penyimpanan**: MySQL 8.4, Redis 7.4, Nginx, Docker & Docker Compose

---

## Menjalankan Proyek dengan Docker Compose

1. Masuk ke direktori compose dan salin berkas environment:
   ```bash
   cd rt-ocr-compose
   cp .env.example .env
   ```
2. Sesuaikan variabel penting di `.env` (`APP_KEY`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`, `OCR_SERVICE_KEY`, `OCR_ENVIRONMENT`, serta `FASTAPI_MODEL_PATH`).
3. Jalankan seluruh layanan:
   - **Mode lokal** (membuka port `8081` untuk web dan `8001` untuk FastAPI):
     ```bash
     docker compose up -d --build --wait --wait-timeout 420
     ```
   - **Mode server / production** (tanpa `compose.override.yaml`):
     ```bash
     docker compose -f compose.yaml up -d --build --wait --wait-timeout 420
     ```
4. Jalankan migrasi database pada pemasangan pertama:
   ```bash
   docker compose exec laravel-app php artisan migrate --force
   ```

Dokumentasi detail masing-masing komponen tersedia di:
- [README Aplikasi Web (`pendataan-ocr`)](./pendataan-ocr/README.md)
- [README Layanan OCR (`fast-api`)](./fast-api/README.md)
- [Panduan Backup & Restore (`rt-ocr-compose`)](./rt-ocr-compose/scripts/README-backup.md)

---

## Dataset & Sitasi

Model deteksi KTP pada proyek ini dilatih menggunakan dataset berikut:

- [DETEKSI KTP INDONESIA - v9 2025-07-04 9:38am](https://universe.roboflow.com/ocr-ktp-indoneisa/deteksi-ktp-indonesia/dataset/9)

```bibtex
@misc{ deteksi-ktp-indonesia_dataset,
  title = { DETEKSI KTP INDONESIA Dataset },
  type = { Open Source Dataset },
  author = { OCR KTP INDONEISA },
  howpublished = { \url{ https://universe.roboflow.com/ocr-ktp-indoneisa/deteksi-ktp-indonesia } },
  url = { https://universe.roboflow.com/ocr-ktp-indoneisa/deteksi-ktp-indonesia },
  journal = { Roboflow Universe },
  publisher = { Roboflow },
  year = { 2025 },
  month = { aug },
  note = { visited on 2026-12-15 },
}
```

---

## Lisensi

Copyright (c) 2026 RT OCR System. **All Rights Reserved.**

Seluruh kode sumber, model, dokumentasi, dan aset di dalam repositori ini dilindungi hak cipta. Tidak diperkenankan menyalin, memodifikasi, mendistribusikan, atau menggunakan bagian mana pun dari repositori ini tanpa izin tertulis dari pemilik hak cipta. Lihat berkas [LICENSE](./LICENSE) untuk detail lengkap.

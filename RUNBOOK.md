# OPERATIONAL RUNBOOK — ORDER PROCESSING ENGINE

## 1. Peta Arsitektur & Inventaris Port

| Layanan      | Image / Sumber     | Port Internal | Port Eksternal |
|--------------|--------------------|---------------|----------------|
| frontend     | ope-frontend:<tag> | 80            | 80             |
| api          | ope-backend:<tag>  | 3000          | 3000           |
| worker       | ope-backend:<tag>  | -             | -              |
| postgres     | postgres:16-alpine | 5432          | - (internal)   |
| redis        | redis:7-alpine     | 6379          | - (internal)   |
| prometheus   | prometheus:v3.1.0  | 9090          | 9090           |
| grafana      | grafana:11.5.0     | 3000          | 3001           |
| alertmanager | alertmanager:v0.28.1 | 9093          | 9093           |

Alur: Push/PR → CI & Vitest → Security Gate → Docker Build → Registry → CD & Migration → Metrics & Alert

## 2. Prosedur Deployment Standar (Rilis SemVer)

1. Buka Pull Request ke `main`, pastikan CI Gate dan DevSecOps Gate berstatus hijau (coverage >= 70%, 0 leak, 0 CVE high/critical).
2. Lakukan Squash and Merge, lalu buat tag:
   ```bash
   git checkout main && git pull origin main
   git tag -a vX.Y.Z -m "chore(release): vX.Y.Z"
   git push origin vX.Y.Z
   ```
3. Pantau migrasi SQL dan pastikan `GET /healthz/ready` mengembalikan HTTP 200.

## 3. Prosedur Disaster Recovery & Rollback (< 3 Menit)

1. Cek versi stabil terakhir pada `.last_good_release` (contoh: `1.0.0`).
2. Jalankan:
   ```bash
   IMAGE_TAG=1.0.0 docker compose -f deployments/docker-compose.yml up -d --no-deps api worker frontend
   ```
3. Verifikasi:
   ```bash
   docker compose -f deployments/docker-compose.yml ps
   curl -i http://localhost:3000/healthz/ready
   ```

**DILARANG** memakai `docker compose down -v` karena volume PostgreSQL akan terhapus.

Catatan: rollback image tidak membatalkan migrasi database. Pastikan skema terbaru masih kompatibel dengan versi lama.

## 4. Panduan Triage Alert (Incident Response)

| Alert | Pemeriksaan | Tindakan |
|-------|-------------|----------|
| HighCpuUtilization (> 80%) | Panel RPS di Grafana, `docker compose -f deployments/docker-compose.yml logs --tail=100 api worker` | Hentikan sumber beban uji atau tambah kapasitas. Rollback jika mulai terjadi setelah rilis baru. |
| HighMemoryHeap (> 850MB) | Tren heap di Grafana (terus naik = indikasi memory leak) | `docker compose -f deployments/docker-compose.yml restart api`. Rollback jika berulang. |
| ApiServiceDown | `docker compose -f deployments/docker-compose.yml ps` dan `logs --tail=100 api` | Periksa koneksi PostgreSQL/Redis, restart api, rollback jika tetap gagal. |

## 5. Pencatatan Insiden & Post-Mortem (Blameless)

- Tanggal Pengujian : 29 Desember 2026
- Versi Uji Beban   : 1.0.0
- MTTD (Deteksi)    : ± 1 menit (perkiraan dari Grafana dan Discord)
- MTTR (Pemulihan)  : 8 detik (dari perintah rollback sampai /healthz/ready merespons sukses)
- Akar Penyebab     : Lonjakan request dari uji beban
- Dampak            : CPU API mencapai ± 111%, RPS ± 4.000, heap puncak ± 110 MB, alert HighCpuUtilization FIRING
- Tindak Lanjut     : Tambah replika/kapasitas API dan terapkan rate limiting sebelum Flash Sale

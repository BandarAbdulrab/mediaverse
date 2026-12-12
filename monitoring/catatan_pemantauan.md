# Catatan Pemantauan Server (Member 6: Naila)

Folder ini berisi catatan pemantauan server MediaVerse di IDCloudHost. Pada proyek ini tidak dipakai CloudWatch Agent (layanan AWS); pemantauan memakai console IDCloudHost dan perintah terminal pada server.

## Perintah snapshot kesehatan server

Dijalankan di server (lewat SSH atau Web Console). Semua perintah hanya membaca, tidak mengubah apa pun.

```bash
free -h && swapon --show && df -h / /mnt/s3media && sg docker -c "docker stats --no-stream"
```

| Perintah | Fungsi |
| --- | --- |
| `free -h` | Pemakaian RAM (perhatikan kolom *available*) |
| `swapon --show` | Status swap (cadangan RAM di disk) |
| `df -h / /mnt/s3media` | Ruang disk server dan status mount penyimpanan |
| `docker stats --no-stream` | CPU dan RAM tiap container (Jellyfin dan Nginx) pada saat itu |

## Kondisi dasar (baseline), 18 November 2026

- RAM terpakai sekitar 0,7 GB dari 1,9 GB (35%)
- Disk 39% (7,2 GB dari 19 GB)
- Rata-rata beban CPU hampir nol
- Mount penyimpanan sebelum Rclone aktif: `/mnt/s3media` masih disk server (`/dev/vda1`); sesudah aktif tampil sebagai `mediaverse-s3:mediaverse-storage-kelompok6`

## Ringkasan hasil pengukuran (3 Desember 2026)

| Skenario | Jam (WIB) | RAM terpakai | CPU Jellyfin | Catatan |
| --- | --- | --- | --- | --- |
| Origin, 10 user, cold (Run 1) | 10.52 - 10.56 | 665 MiB (sesudah tes, 11.03) | 1,11% (sesudah tes) | Snapshot setelah tes, bukan puncak |
| Origin, 10 user, warm (Run 2) | 11.06 - 11.09 | 676 MiB (sesudah tes, 11.09) | 0,02% (sesudah tes) | Snapshot setelah tes, bukan puncak |
| Origin, 25 user, cold (Run 3) | 11.34 - 11.37 | 663 MiB (puncak teramati) | 0,04% | Snapshot manual tengah dan akhir tes |
| Origin, 25 user, warm (Run 4) | 11.42 - 11.45 | 678 MiB (puncak teramati) | 0,62% | Log Nginx: 292 respons 206, 45 respons 499, 0 error server |
| Melalui Cloudflare (2 run) | 12.46 - 12.49 dan 12.56 - 12.59 | puncak 841 MiB | puncak 59,65% dan 39,57% | Log otomatis, periode 12.42 - 16.51 |

Data CPU dan RAM saat pengujian diambil oleh Bandar melalui Web Console IDCloudHost.

## Kendala yang dicatat

- Grafik Metrics di console IDCloudHost sempat menampilkan "No data" untuk CPU, Disk I/O, dan Network pada 3 Desember 2026, sementara status VM tetap RUNNING.
- Akses SSH ke server sempat timeout pada port 22 dari beberapa jaringan pada tanggal yang sama.
- Snapshot manual (Run 3 dan Run 4) dapat melewatkan lonjakan CPU singkat di sela pengambilan data.

## File terkait

- `docs/cost_analysis/catatan_biaya.xlsx`: rincian biaya, catatan saldo harian, dan skenario 1.000 pengguna.

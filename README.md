# MediaVerse — Cloud-Based Media Streaming Service with Jellyfin

**MediaVerse** is a personal cloud-based media streaming platform built by **Group 6 (Kelompok 6)** for the **Cloud Computing** final project, Informatics Study Program, Faculty of Science and Technology, **Universitas Islam Negeri Prof. K. H. Saifuddin Zuhri Purwokerto (2026)**.

The system deploys [Jellyfin](https://jellyfin.org/) and [Nginx](https://nginx.org/) in Docker containers on an **IDCloudHost** virtual machine (Jakarta), separates media storage onto **IDCloudHost S3-compatible Object Storage** via a read-only **Rclone FUSE** mount, secures public access with **Let's Encrypt TLS** and **Cloudflare Free CDN**, and delivers standardized **720p H.264/AAC** videos via **Direct Play**.

---

## Project Deliverables

| Deliverable | Link / Location |
| --- | --- |
| **Presentation Video (15–20 min)** | [Watch on Google Drive](https://drive.google.com/file/d/1wyk9yUkw6D9j8CsO-Iag4_aUjaYlcYjV/view?usp=sharing) |
| **Final Report (PDF)** | [`docs/report/Laporan_MediaVerse_Kelompok6.pdf`](docs/report/Laporan_MediaVerse_Kelompok6.pdf) |
| **Presentation Slides (PDF)** | [`docs/report/PPT_Kelompok6_MediaVerse.pdf`](docs/report/PPT_Kelompok6_MediaVerse.pdf) |
| **Architecture Documentation** | [`docs/architecture/README.md`](docs/architecture/README.md) |
| **Cost Analysis & Billing Sheet** | [`docs/cost_analysis/catatan_biaya.xlsx`](docs/cost_analysis/catatan_biaya.xlsx) |
| **Server Monitoring Notes** | [`monitoring/catatan_pemantauan.md`](monitoring/catatan_pemantauan.md) |
| **Security Audit Scripts & Notes** | [`security/README.md`](security/README.md) |
| **Load Test Scripts & Results** | [`tests/k6/streaming_load_test.js`](tests/k6/streaming_load_test.js), [`tests/jmeter/streaming_load_test.jmx`](tests/jmeter/streaming_load_test.jmx), [`tests/results/`](tests/results/) |

> **Public URL (during evaluation):** `https://mediaverse6.my.id` (origin: `https://mediaverse-origin.duckdns.org`). Cloud resources are scheduled for teardown after final grading to avoid ongoing charges.

---

## System Architecture

```mermaid
flowchart LR
    Client["End Users & Browsers<br/>(Direct Play 720p)"] -->|HTTPS 443| CF["Cloudflare Free CDN<br/>mediaverse6.my.id"]
    CF -->|HTTPS 443<br/>Cache MISS / API| FW["Cloud Firewall + UFW<br/>TCP 22, 80, 443 only"]
    subgraph VM["IDCloudHost VM (2 vCPU • 2 GB RAM • 20 GB SSD • Ubuntu 24.04)"]
        FW --> Nginx["Nginx Reverse Proxy<br/>172.28.0.10 • 128 MiB<br/>TLS 1.2/1.3 (SSL Labs A+)"]
        Nginx -->|HTTP 8096 internal| Jellyfin["Jellyfin 10.10.7<br/>172.28.0.20 • 1200 MiB<br/>Direct Play only"]
        Jellyfin -->|Read-only bind /media| Rclone["Rclone FUSE Mount<br/>/mnt/s3media (3 GB VFS cache)"]
    end
    Rclone -->|S3 API HTTPS| S3["IDCloudHost S3 Bucket<br/>mediaverse-storage-kelompok6<br/>7 videos • 288.9 MiB"]
```

For full component details, network topology, and adaptations from the initial AWS proposal, see [`docs/architecture/README.md`](docs/architecture/README.md).

---

## Cloud Services & Tech Stack

| Category | Technology / Service | Role |
| --- | --- | --- |
| **Compute** | IDCloudHost VM (Ubuntu 24.04 LTS, 2 vCPU, 2 GB RAM, 20 GB SSD, 2 GB swap) | Hosts Dockerized Nginx & Jellyfin |
| **Containerization** | Docker & Docker Compose (`jellyfin/jellyfin:10.10.7`, `nginx:1.27-alpine`) | Isolated, reproducible runtime with memory limits |
| **Object Storage** | IDCloudHost S3-compatible Object Storage (private bucket) + Rclone FUSE | Decoupled media storage (`288.9 MiB`, mounted read-only via systemd) |
| **CDN & DNS** | Cloudflare Free (SSL/TLS Full, Always Use HTTPS), `mediaverse6.my.id`, DuckDNS | Edge HTTPS termination, static caching, origin IP masking |
| **Security** | IDCloudHost Cloud Firewall, UFW, Fail2ban, SSH key-only, Let's Encrypt Certbot | Layered network, host, and transport security |
| **Media Pipeline** | FFmpeg (local batch transcoding) + AWS CLI (`aws s3 sync`) | Pre-encodes all assets to 720p H.264 / AAC with `+faststart` |
| **Testing & Monitoring** | Grafana k6 v2.4.0, Apache JMeter 5.6.3, IDCloudHost Metrics, `docker stats` | Load testing, latency/throughput measurement, and telemetry |

---

## Repository Structure

```text
mediaverse/
├── docker/
│   ├── docker-compose.yml              # Production stack: Jellyfin + Nginx on 172.28.0.0/24
│   ├── docker-compose.staging.yml      # Staging override exposing port 8096 locally
│   ├── nginx/
│   │   ├── http-only.conf              # Bootstrap HTTP config for Let's Encrypt ACME challenge
│   │   ├── https.conf                  # Production HTTPS reverse proxy, TLS 1.2/1.3 & headers
│   │   └── conf.d/.gitkeep             # Active Nginx vhost generated at deploy time
│   └── scripts/
│       └── init-cert.sh                # Automated Certbot issuance & Nginx reload hook setup
├── storage/
│   ├── rclone.conf.example             # Sample Rclone S3 remote configuration (no secrets)
│   └── systemd/
│       └── rclone-s3-mount.service     # Systemd unit mounting the S3 bucket read-only
├── sample_media/
│   ├── metadata_catalog.json           # Catalog of 7 royalty-free test videos & licenses
│   └── transcode_samples.sh            # FFmpeg batch script for 720p H.264/AAC + faststart
├── security/
│   ├── README.md                       # Security audit summary & script reference
│   ├── ufw-setup.sh                    # UFW firewall baseline (allow 22, 80, 443)
│   ├── audit-ssh.sh                    # Audits ~/.aws, rclone.conf perms, sshd & ro mount
│   ├── check-fail2ban.sh               # Verifies Fail2ban sshd jail status
│   ├── test-port-8096.sh               # Confirms Jellyfin port 8096 is blocked externally
│   ├── test-tls.sh                     # Verifies TLS 1.2/1.3 accepted and TLS 1.1 rejected
│   ├── test-headers.sh                 # Verifies all 4 Nginx security headers
│   └── test-token-isolation.sh         # Tests unauthenticated access against API/HLS/stream
├── tests/
│   ├── k6/streaming_load_test.js       # k6 load test script (sequential 1 MiB Range reads)
│   ├── jmeter/streaming_load_test.jmx  # Apache JMeter 5.6.3 load test plan
│   └── results/                        # Raw k6 JSON summaries (Origin & Cloudflare runs)
├── monitoring/
│   └── catatan_pemantauan.md           # Server baseline & load-test resource telemetry
└── docs/
    ├── architecture/README.md          # Deployed architecture diagram & design trade-offs
    ├── cost_analysis/catatan_biaya.xlsx # Actual spending log & 1,000-user scaling model
    └── report/
        ├── Laporan_MediaVerse_Kelompok6.pdf  # Final written report
        └── PPT_Kelompok6_MediaVerse.pdf      # Presentation slide deck
```

---

## Key Results Summary

### 1. Cross-Device Direct Play Verification
All 4 tested client devices played the standardized 720p H.264/AAC videos over HTTPS (`https://mediaverse6.my.id`) via **Direct Play** with **0 corrupted frames**:

| Device / Browser | Network | Direct Play | Dropped Frames | Corrupted Frames |
| --- | --- | --- | --- | --- |
| Desktop Chrome | Wi-Fi | Yes | 0 | 0 |
| Desktop Firefox | Wi-Fi | Yes | 0 | 0 |
| iPhone Safari | Wi-Fi | Yes | 0 | 0 |
| Android Chrome | 4G/LTE | Yes | 2 | 0 |

### 2. Security Audit
- **SSL Labs Rating:** **A+** (TLS 1.3 & TLS 1.2 enabled; TLS 1.1 rejected).
- **Network & Host Hardening:** Cloud Firewall (`sg-mediaverse`) + UFW restrict inbound access to TCP `22, 80, 443`; port `8096` times out externally; Fail2ban active (37 failed SSH attempts detected, 4 IPs banned); SSH password & root login disabled; `rclone.conf` restricted to `chmod 600`; S3 mount enforced `--read-only`.
- **Nginx Security Headers:** **4 / 4** verified on `/`, `/web/`, and `/Videos/` after PR #4 (`Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`).
- **Documented Open Finding:** `/Users` and `/Videos/{id}/master.m3u8` properly return `401 Unauthorized` without a token, while `/Videos/{id}/stream?static=true` still returns `206 Partial Content` if a caller knows the item ID. Recommended mitigation is enforcing `api_key` or `X-Emby-Token` validation at Nginx.

### 3. Load Testing & Server Telemetry (3 December 2026)
Executed with **k6 v2.4.0** using `clip4_720p.mp4` (`5.3 MiB`, five sequential `1 MiB` HTTP Range requests per virtual user):

| Run | Requests | Error Rate | Avg Duration (per 1 MiB) | p95 Duration | Throughput |
| --- | --- | --- | --- | --- | --- |
| Origin 10 VUs (cold) | 194 | 0.00% | 7.31 s | 22.30 s | 1.1 MB/s |
| Origin 10 VUs (warm) | 250 | 0.00% | 5.11 s | 15.49 s | 1.5 MB/s |
| Origin 25 VUs (cold) | 227 | 2.20% | 16.51 s | 45.33 s | 1.3 MB/s |
| Origin 25 VUs (warm) | 151 | 12.58% | 23.87 s | 60.00 s | 716 kB/s |
| Cloudflare 10 VUs (uncached) | 39 | 38.46% | 33.70 s | 60.00 s | 199 kB/s |
| Cloudflare 25 VUs (uncached) | 165 | 1.21% | 21.78 s | 49.63 s | 933 kB/s |

- **Cloudflare Caching Observation:** Static web assets (`/web/index.html`) verified `cf-cache-status: HIT`, while video stream responses returned `cf-cache-status: DYNAMIC` (0% video cache hit rate during the test runs).
- **Resource Utilization:** Idle RAM ~0.6–0.7 GiB / 1.9 GiB; peak recorded load-test RAM **841 MiB** (swap max 5.0 MiB); peak recorded Jellyfin CPU **59.65%**; 0 server 5xx errors in monitored Nginx logs.

### 4. Cost Analysis
- **Actual Running Cost:** **~Rp 87.507 / month** (~Rp 2.890 / day), excluding domain (`Rp 5.500` first year; `Rp 30.000/yr` renewal):
  - IDCloudHost VM (2 vCPU, 2 GB RAM, 20 GB SSD): `Rp 87.000 / month`
  - IDCloudHost Object Storage (`0.28 GB`): `Rp 507 / month`
  - Attached Floating IP & Cloudflare Free CDN: `Rp 0 / month`
- **1,000-User Scaling Estimate:** **~Rp 3.085.500 / month** (~Rp 3.100 / user / month) across 2x 4 vCPU / 8 GB VMs, 1 load balancer, and 1,000 GB Object Storage (details in [`docs/cost_analysis/catatan_biaya.xlsx`](docs/cost_analysis/catatan_biaya.xlsx)).

---

## Deployment & Usage Guide

### 1. Mount S3 Object Storage (on the VM)
1. Configure Rclone credentials in `/home/ubuntu/.config/rclone/rclone.conf` (using [`storage/rclone.conf.example`](storage/rclone.conf.example) as a starting point, pointed at your S3 endpoint) and lock permissions:
   ```bash
   chmod 600 ~/.config/rclone/rclone.conf
   ```
2. Install and enable the read-only systemd mount service:
   ```bash
   sudo cp storage/systemd/rclone-s3-mount.service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now rclone-s3-mount.service
   ```

### 2. Deploy Docker Stack & HTTPS Certificate (on the VM)
```bash
cd docker
chmod +x scripts/init-cert.sh
./scripts/init-cert.sh origin.example.com admin@example.com
```
This script bootstraps HTTP-only Nginx, issues a Let's Encrypt certificate via Certbot webroot, switches to [`docker/nginx/https.conf`](docker/nginx/https.conf), reloads Nginx, and installs the automatic renewal hook.

### 3. Prepare Sample Media (Local Workstation)
```bash
cd sample_media
./transcode_samples.sh
```
Uploads standardized 720p H.264/AAC MP4 files directly to the S3 bucket using `aws s3 sync`.

### 4. Run Security Checks & Load Tests
```bash
# Security checks (see security/README.md for server vs. external scripts)
./security/test-tls.sh
./security/test-headers.sh
ITEM=<video_item_id> ./security/test-token-isolation.sh

# k6 load test (do not commit real API keys)
k6 run \
  -e BASE_URL=https://mediaverse6.my.id \
  -e ITEM_ID=<video_item_id> \
  -e API_KEY=<jellyfin_api_key> \
  -e USERS=10 \
  tests/k6/streaming_load_test.js
```

---

## Sample Media Attribution

All 7 sample videos listed in [`sample_media/metadata_catalog.json`](sample_media/metadata_catalog.json) are royalty-free / Creative Commons assets (stored in S3, not committed to Git):
- **Big Buck Bunny** & **Sintel** (first 8 minutes each) — © Blender Foundation ([peach.blender.org](https://peach.blender.org), [durian.blender.org](https://durian.blender.org)), licensed under **CC-BY 3.0**.
- **5 short test clips** (`clip1`–`clip5`) — Pexels contributors, licensed under the **Pexels License**.

---

## Team Members — Group 6 (Kelompok 6)

| Name | NIM | Role & Contributions |
| --- | --- | --- |
| **Bandar Qaid Ahmed Abdulrab** | 244110601013 | Project Lead & Compute Architect: IDCloudHost VM setup, Docker Compose (Jellyfin & Nginx), Let's Encrypt HTTPS, repo governance |
| **Vani Oktaviani** | 244110601051 | Storage & CDN Engineer: IDCloudHost S3 Object Storage, Rclone FUSE systemd mount, Cloudflare Free CDN & SSL routing |
| **Desy Arifah Prastyaningsih** | 244110601016 | Media Pipeline Engineer: 720p H.264/AAC FFmpeg batch transcoding, S3 library upload, metadata catalog |
| **Aghnia Syakira Ramadhani** | 244110601003 | Security & Governance Engineer: Firewall/UFW/Fail2ban audit, TLS & Nginx header verification, token isolation testing |
| **Anisa Eka Suraya** | 244110601007 | Performance Engineer: k6 & JMeter load test design, execution across Origin/Cloudflare scenarios, latency & throughput analysis |
| **Naila Gusti Awalia Rizki** | 244110601040 | FinOps & Monitoring Engineer: Server telemetry, actual cloud cost tracking, 1,000-user scaling cost model |
| **Hilmy Atila Rafif** | 244110601025 | Technical Writer & Video Producer: Final report compilation & formatting, presentation script, 15–20 min presentation video |

**Lecturer:** Adi Wahyu Candra Kusuma, M.Kom — Cloud Computing, UIN Prof. K. H. Saifuddin Zuhri Purwokerto.
